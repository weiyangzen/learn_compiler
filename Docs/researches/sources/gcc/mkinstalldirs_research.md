# Research: sources/gcc/mkinstalldirs

**Purpose**

- Creates directory hierarchies portably for build/install workflows, with optional directory mode assignment.
- Exists mainly for portability to hosts whose `mkdir -p` behavior was historically inconsistent or unsafe.

**Important APIs/data structures**

- Supported options: `-h`, `--help`, `--version`, and `-m MODE`.
- Internal state: `dirmode`, `errstatus`, and path-component iteration through `IFS=/`.

**Control flow**

- Parses options, ignoring leading arguments that are already existing directories.
- Fast-paths to native `mkdir -p` if GNU-style `mkdir --version` probing succeeds and the selected mode is compatible.
- Otherwise falls back to manual per-component creation and optional `chmod`, carefully handling absolute paths and components beginning with `-`.
- Returns a collected nonzero status if any creation or chmod step fails.

**Dependencies**

- Pure shell utility with `mkdir`, `chmod`, `rmdir`, and basic POSIX facilities.
- Maintained by Automake and typically bundled alongside generated install rules.

**Integration points**

- Used by configure/make install paths when a portable directory-creation helper is needed.
- Appears in Automake-generated makefile prerequisites and installation recipes.

**Risks**

- The manual fallback path is more verbose and less atomic than native `mkdir -p`.
- Historical portability logic makes the script longer and easier to break with casual edits.

**Test/build signals**

- Success is visible as `mkdir ...` and optional `chmod ...` traces plus the created directory tree.
- The fast path prints the `mkdir -p -- ...` command before delegating.
