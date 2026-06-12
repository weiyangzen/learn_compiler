# Research: sources/gcc/maintainer-scripts/update_version_git

**Purpose**

- Automates GCC version-date and ChangeLog regeneration work against a fresh clone of the `master` branch.
- Serves as a thin wrapper around `contrib/gcc-changelog/git_update_version.py`.

**Important APIs/data structures**

- Shell variables: `GITROOT`, `TMPDIR`, `BASEDIR`, `SUBDIR`, `GIT`.
- External tools: `mktemp`, `git clone`, `python3`, and `cp`.

**Control flow**

- Selects a temporary root, preferring `/sourceware/snapshot-tmp/gcc` when present.
- Creates a temporary working directory, clones `master`, copies `contrib/gcc-changelog`, and runs `git_update_version.py -p`.
- Captures the helper's exit status, returns to `TMPDIR`, and removes the temporary tree before exiting with the same status.

**Dependencies**

- Requires Git access to the GCC repository and Python 3.
- Assumes the cloned tree contains `contrib/gcc-changelog/git_update_version.py`.

**Integration points**

- Used in maintainer workflows where version/date stamps and generated ChangeLog entries need to be refreshed from Git history.
- Delegates almost all substantive logic to the Python helper inside the cloned source tree.

**Risks**

- The script is intentionally thin, so failures in cloning or the Python helper are surfaced almost directly.
- It hardcodes `master`; it is not suitable for release branches without modification.

**Test/build signals**

- Success is the wrapped Python script returning zero after operating on the temporary clone.
- Operational signals are clone success and a clean temporary-directory cleanup.
