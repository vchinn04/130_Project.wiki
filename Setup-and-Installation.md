# Setup and Installation

### Prerequisites

Before setting up Match.AI, ensure the following are installed and configured:

- **Node.js** (v16 or higher)
- **pnpm** (preferred package manager)
- **AWS CLI** with valid credentials configured locally

---

### Steps to Install and Run

1. **Clone the Repository**  
   Clone the Match.AI repository from GitHub:  
   `git clone <repository-url>`  
   `cd <repository-directory>`

2. **Install Dependencies**  
   Use `pnpm` to install the required packages:  
   `pnpm install`

3. **Set Up Environment Variables**  
   - Locate the `.env.example` file in the root directory.  
   - Duplicate it and rename it to `.env.local`.  
   - Populate the following fields with your credentials:  
     ```
     NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=<your_clerk_publishable_key>
     CLERK_SECRET_KEY=<your_clerk_secret_key>
     OPENAI_API_KEY=<your_openai_api_key>
     ```

4. **Run the Application Locally**  
   Start the development server using the following command:  
   `pnpm dev`  
   The application will be accessible at `http://localhost:3000`.

---

### Deployment (Optional)

To deploy Match.AI, use the **SST CLI** to set up resources in AWS:

1. **Deploy to AWS**  
   Run the deployment command:  
   `pnpm deploy`  
   This command provisions all required AWS resources, such as DynamoDB tables and S3 buckets, and links them with the application.

2. **Production Environment**  
   For production deployments, ensure the `sst.config.ts` file is updated with the `retain` policy for resources to prevent accidental deletions.

---

### Troubleshooting

- If the development server fails to start, verify that all environment variables are set correctly.
- Ensure AWS CLI credentials are properly configured for deployment.
- Use the SST logs to debug deployment issues:  
   `pnpm logs`

For further assistance, refer to the project's GitHub repository or open an issue.

---

### Additional Resources

- [SST Documentation](https://docs.sst.dev/)
- [AWS CLI Configuration Guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html)
- [pnpm Documentation](https://pnpm.io/)
