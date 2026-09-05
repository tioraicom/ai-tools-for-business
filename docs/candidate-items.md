# Candidate pool

What was considered for this list, what was verified, and what was left out.

Two things are deliberately absent, and neither is an oversight:

- **Internal scores and per-product rejection notes.** Editorial scoring stays out of a
  public repository. Exclusions below are given as neutral categories, not as judgements
  about named companies.
- **A per-candidate TiorAI URL map.** Capturing a TiorAI link for every candidate would
  produce exactly the backlink list this portfolio's own rules prohibit.

## Sources of candidates

| Source | Role |
|---|---|
| TiorAI's published AI tools catalogue | Read-only, used to shortlist candidates and to confirm product identity. No description or stored URL was carried through |
| Direct knowledge of the category | Used to fill gaps the catalogue does not cover well and to remove products that have since shut down or been absorbed |
| The vendor's own site | The authority for every fact that ships: current name, canonical URL, pricing tier, platform support |

Category assignment, pricing, and platform labels from the catalogue were treated as
*signals*, never as published values. The catalogue's own taxonomy is far too large and too
redundant to publish, so this repository defines its own.

## Pool

| Stage | Count |
|---|---:|
| Candidates considered | 480 |
| Shortlisted after scope filtering | 196 |
| **Published** | **127** |

## Why candidates were dropped

- **No departmental owner.** The largest exclusion, and the one that distinguishes this
  repository from `awesome-ai-tools`. A capable general assistant that nobody in particular
  buys does not belong in a list organised by who buys things.
- **No public information.** Several enterprise products publish nothing beyond a contact
  form. They cannot be described accurately, so they were not listed.
- **Consumer product.** Personal productivity applications with no business purchase.
- **AI incidental to a large platform.** Vertical software that added one feature does not
  become an AI tool for this purpose.
- **Second and third departments.** Roughly forty candidates qualified for more than one
  category. Each was assigned to the function that owns the budget, and the duplicates were
  dropped rather than cross-listed.

## Verification

Every published entry had its official URL resolved over HTTP before release, following
redirects to the canonical destination. 127 distinct external URLs were checked:
119 answered normally, 8 returned a bot-protection or rate-limit
response, and 0 were broken.

A `401`, `403`, `405`, `429`, or `999` was never treated as evidence that a site is dead. Each
was re-probed by a second route and reasoned about rather than acted on automatically. No
entry was removed on the basis of a single failed request.

Time-sensitive facts — pricing tier, whether a free plan still exists, product availability,
renames, acquisitions, shutdowns, platform support — were re-checked against the vendor at
build time regardless of what the catalogue record said.
