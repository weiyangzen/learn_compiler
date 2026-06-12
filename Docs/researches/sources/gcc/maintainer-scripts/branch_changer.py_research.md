# Research: sources/gcc/maintainer-scripts/branch_changer.py

**Purpose**

- Batch-edits GCC Bugzilla issues around release branch transitions.
- Supports regression-summary prefix updates, target milestone migration, optional comments, and `known_to_fail` augmentation.

**Important APIs/data structures**

- Main domain object: `Bug`, which wraps the REST payload and exposes summary/milestone mutation helpers.
- Bug parsing fields: `versions`, `fail_versions`, `is_regression`, and `regex_match`.
- Network API usage: `requests.get` and `requests.put` against `https://gcc.gnu.org/bugzilla/rest.cgi/bug`.
- Version ordering uses `semantic_version.Version`.

**Control flow**

- Parses CLI flags for either release-prefix editing (`--remove`, `--add`) or milestone replacement (`--new-target-milestone`).
- `Bug.get_bugs` fetches matching issues from Bugzilla REST.
- For regression-prefix mode, `search()` filters to summaries matching the `[X Regression]` pattern, edits the in-memory version list, and optionally updates the summary.
- For milestone mode, `replace_milestone()` fetches all bugs on an old milestone and lets `change_milestone()` decide whether the new milestone is valid based on branch-major matching or regression membership.
- Dry-run is the default; actual mutations only occur with `--doit`.

**Dependencies**

- Requires Python 3 plus `requests` and `semantic_version`.
- Depends on GCC Bugzilla custom fields like `cf_known_to_fail`.
- Assumes summary formatting matches the regex `(.*\\[)([0-9\\./]*)( [rR]egression])(.*)`.

**Integration points**

- Used by release managers during branch rollover and regression-tracking maintenance.
- Operates entirely through Bugzilla's HTTP API, so it does not modify the source tree.

**Risks**

- Regex-based summary editing is brittle if Bugzilla summaries deviate from the expected regression prefix format.
- There is little HTTP error handling beyond printing `requests.put` responses in write mode.
- The script can affect many bugs at once, so missing `--doit` protection would be high-impact if changed.

**Test/build signals**

- Dry-run output is the primary validation path: it prints per-bug planned changes and final modification counts.
- Runtime success depends on valid API keys, Bugzilla availability, and expected custom fields.
- No local tests are defined here; failures surface as assertion errors, malformed API payload handling, or unexpected Bugzilla responses.
