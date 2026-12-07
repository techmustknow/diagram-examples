# diagram-examples

Example architecture and pipeline diagrams, generated with an AI agent skill and delivered as standalone HTML/SVG files.

## Skills used

| Skill | Source | What it does |
|---|---|---|
| `diagram-design` | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | Produces branded, consistent diagrams (architecture, flowchart, sequence, ER, timeline and many more) as HTML/SVG/PNG. |

The skill is installed in `.agents/skills/diagram-design` and `.claude/skills/diagram-design`, and pinned in `skills-lock.json` (commit `bba73a8`).

## Diagrams

| File | Diagram | Shows |
|---|---|---|
| [`cicd-pipeline.html`](cicd-pipeline.html) | CI/CD pipeline | Git webhook, then Jenkins build and test, Docker image build, push to a registry, Kubernetes rollout, and a Slack/email alert on failure. |
| [`kafka-events.html`](kafka-events.html) | Kafka event-driven architecture | Order and Payment services publishing to `orders` and `payments` topics (3 partitions each), consumed by Inventory, Analytics and Notifications consumer groups. |
| [`rag-pipeline.html`](rag-pipeline.html) | RAG pipeline | Offline indexing (documents, ingest and chunk, embeddings, vector store) and online query (retriever, top-k search, LLM, cited answer). |

### Previews

**CI/CD pipeline**

![CI/CD pipeline](cicd-pipeline.png)

**Kafka event-driven architecture**

![Kafka event-driven architecture](kafka-events.png)

**RAG pipeline**

![RAG pipeline](rag-pipeline.png)

Each diagram is also available as `.svg` and `.png` next to its `.html` source. Open any `.html` file in a browser to view it. Each is self-contained, with no build step.

## How you can use this

- **As reference:** browse the three diagrams for the visual style and level of detail the skill produces.
- **As templates:** copy an `.html` file, edit the node labels and arrows, and you have a diagram for your own system.
- **Generate your own:**
  1. Install the skill: `npx skills add cathrynlavery/diagram-design` (or copy it into `.claude/skills/`).
  2. Open your agent (for example Claude Code) in your project.
  3. Ask in plain language, such as "draw a sequence diagram of our login flow" or "make an architecture diagram of this repo".
  4. Export the result as HTML, SVG or PNG for docs, slides or pull requests.
- **In docs and PRs:** embed the exported SVG/PNG in a README, ADR or design doc so architecture stays visual and versioned in git.
