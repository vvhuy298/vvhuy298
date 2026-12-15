### Huy Văn

Software engineer working on backend, cloud infrastructure and applied LLM systems for e-commerce and business tools in Japan.

These write-ups cover systems I designed or built at work. Each one explains the architecture, the decisions I made and why, and what testing showed. The source code belongs to the projects and is not published.

| Project | What I built | Stack |
|---|---|---|
| [**Edge Waiting Room**](https://vvhuy298.github.io/waiting-room/) · [repo](https://github.com/vvhuy298/waiting-room) | A waiting room for flash sales that decides every request at the CDN edge and closes within seconds of the store slowing down. Includes the staging burst tests that shaped it. | CloudFront Functions, Lambda, DynamoDB, AWS CDK |
| [**Japanese Document AI**](https://vvhuy298.github.io/japanese-document-ai/) · [repo](https://github.com/vvhuy298/japanese-document-ai) | Two LLM pipelines: reading photographed shipping waybills into structured rows, and screening product names for trademark risk against a public registry. | Python, FastAPI, Laravel, Vue |
| [**Image Proofing**](https://vvhuy298.github.io/image-proofing/) · [repo](https://github.com/vvhuy298/image-proofing) | Designed the complete review flow for a team-built artwork proofing tool: reference matching, image alignment, difference heatmaps and Japanese/English text checks, with web and Excel review. | Laravel, Python, OpenCV, PaddleOCR |
| [**Multi-tenant Commerce**](https://vvhuy298.github.io/multi-tenant-commerce/) · [repo](https://github.com/vvhuy298/multi-tenant-commerce) | My part of a platform where one deployment serves many shops, each with its own database: cache stampede control, cart locking, AWS delivery and legacy member migration. | Laravel, Nuxt, Terraform, AWS |
| [**Sponsor Activation**](https://vvhuy298.github.io/sponsor-activation/) · [repo](https://github.com/vvhuy298/sponsor-activation) | Match-day sponsor coupons: email OTP sign-in, one coupon per fan, and redemption that holds exactly once when staff scan the same code at the same time. | Postgres, Next.js |
| [**Agent Learning Loop**](https://vvhuy298.github.io/agent-learning-loop/) · [repo](https://github.com/vvhuy298/agent-learning-loop) | A local tool that reads coding-agent session logs, finds recurring mistakes, and turns them into instruction rules that a person approves one by one. | TypeScript, SQLite |
