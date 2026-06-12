# Research: sources/gcc/maintainer-scripts/bugzilla-close-candidate.py

**Purpose**

- Scans open GCC Bugzilla issues for evidence that a fixing Git commit was posted in comments but the bug was not yet closed.
- Produces a text report and grouped Bugzilla URLs for manual follow-up.

**Important APIs/data structures**

- REST helpers: `get_bugs(query)` and direct comment fetches from `/bug/<id>/comment`.
- Comment classifier: `get_branches_by_comments(comments)`, which infers `master` or release-branch versions from historical GCC mail/comment formats.
- Constants controlling coverage: `statuses`, `closure_question`, `start_page`, and `url_page_size`.

**Control flow**

- `search()` paginates backwards through Bugzilla issue chunks, limited to open statuses.
- For each bug, it fetches comments separately, skips bugs already nudged with the standard closure question, and extracts branch names from commit-notification comments.
- Any bug with inferred branches is printed in a formatted table and added to aggregated buglist URLs for batch review.

**Dependencies**

- Requires Python 3 and `requests`.
- Depends on GCC Bugzilla REST payload shapes and comment text conventions from older ViewCVS-era notifications and newer branch-update notices.

**Integration points**

- Intended as a maintainer reporting aid rather than an automated closer.
- Bridges Bugzilla issue state with commit-notification conventions from GCC infrastructure.

**Risks**

- Branch inference is heuristic and text-format dependent; infrastructure wording changes could silently reduce matches.
- The sort key uses `b is 'master'`, which relies on Python string interning and is semantically weaker than `==`.
- It issues one REST call per bug for comments, so it can be slow or noisy against the service.

**Test/build signals**

- A successful run prints the configured page size, a table of candidate PRs, and one or more Bugzilla bulk URLs.
- There are no automated tests or mutation paths; validation is via human inspection of the generated report.
