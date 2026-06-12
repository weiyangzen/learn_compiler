# Research: sources/gcc/missing

**Purpose**

- Wraps commonly required GNU maintainer tools and emits actionable diagnostics when they are absent or too old.
- Lets end users build distributed packages without having the full maintainer toolchain, while still guiding maintainers when regeneration is required.

**Important APIs/data structures**

- Entry modes: `--is-lightweight`, `--run`, help/version, and normal `PROGRAM [ARGS...]`.
- Diagnostic helpers: `program_details()` and `give_advice()`.
- Special handling for exit code `63` as version mismatch and `127` as missing program.

**Control flow**

- Parses wrapper options, then runs the requested program verbatim.
- If the program succeeds, exits zero immediately.
- If invoked for `--help` or `--version`, propagates the real tool's status without advisory text.
- Otherwise, maps the target program name to a normalized tool category and prints contextual advice about when that tool is actually needed.

**Dependencies**

- Requires a POSIX shell plus common utilities like `sed`.
- Consumed by Automake-generated makefiles and configure scripts as part of maintainer-mode rebuild rules.

**Integration points**

- Shipped into many Autotools trees; in GCC it appears among generated build-system prerequisites.
- Bridges end-user package builds and maintainer regeneration workflows for Autoconf/Automake/Bison/Flex/Texinfo tools.

**Risks**

- Advice quality depends on tool-name normalization and hard-coded mappings.
- It intentionally does not recover from real tool execution failures other than missing/too-old cases.

**Test/build signals**

- Primary signal is a prefixed `WARNING:` advisory when a maintainer tool is unavailable.
- Successful invocation of a wrapped tool remains transparent to the caller.
