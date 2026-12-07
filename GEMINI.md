# cld2day Cloud Pricing

The `cld2day` MCP server (https://cld2day.com/mcp) provides public USD list prices and specs for Azure VM sizes, AWS EC2 instance types and Google Compute Engine machine types, refreshed weekly from the Azure Retail Prices API, the AWS Price List API and the Google Cloud Billing Catalog API.

## Tools

- `find_vm_sizes`, `find_aws_instance_types`, `find_gcp_machine_types`: cheapest types for a vCPU, memory, workload, region, OS and architecture requirement.
- `get_vm_size`, `get_aws_instance_type`, `get_gcp_machine_type`: one type's specs and hourly prices in every region.
- `estimate_vm_cost`, `estimate_aws_cost`, `estimate_gcp_cost`: monthly and yearly cost with reservations, savings plans or committed use, and break-even hours.
- `compare_azure_aws`: cheapest type on Azure, AWS and Google Cloud for the same vCPU and memory in nearby regions.
- `estimate_aks_cluster`, `estimate_eks_cluster`, `estimate_gke_cluster`: Kubernetes cluster cost from node pools or pod requests, with Bicep, eksctl or gcloud output and a Word solution design document.
- `get_price_changes`: weekly report of new, retired and repriced types per cloud.

## Region codes

- Azure: `westeurope`, `germanywestcentral`, `eastus`
- AWS: `eu-central-1`, `us-east-1`
- Google Cloud: `europe-west3`, `us-east4`

## Limits

Prices are public USD list prices. They exclude taxes, negotiated discounts, bandwidth and backups. Responses include a `pricesAsOf` date and `url` fields that link to the matching cld2day.com pages.
