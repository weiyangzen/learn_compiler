# Research: sources/gcc/maintainer-scripts/generate_libstdcxx_web_docs

**Purpose**

- Builds libstdc++ online documentation artifacts for a GCC source tree and installs them into a target documentation directory.
- Produces compressed XML/PDF outputs and tarred HTML trees for the libstdc++ manual and API docs.

**Important APIs/data structures**

- Shell variables: `SRCDIR`, `DOCSDIR`, `WORKDIR`, `DESTDIR`, and computed `disabled_libs`.
- External commands: `realpath`, `mktemp`, `configure`, `make`, `doxygen`, `dot`, `dblatex`, `pdflatex`, `makeindex`, `gzip`, and `tar`.

**Control flow**

- Validates exactly two arguments and verifies the source tree contains an executable `configure` and the output directory exists.
- Checks required tooling availability up front.
- Creates temporary build/install roots, configures a documentation-only build with most libraries disabled, and runs `make configure-target`.
- Builds libstdc++ HTML/XML/PDF docs under the target triple directory.
- Post-processes outputs: renames legacy XML names if needed, compresses XML/PDF, archives HTML directories, and copies final artifacts into `DOCSDIR`.
- Cleans up temporary directories.

**Dependencies**

- Requires a buildable GCC source tree with libstdc++ present.
- Assumes a Unix shell environment with TeX, Doxygen, and graph/document conversion tools installed.

**Integration points**

- Intended for web-publication workflows under GCC's onlinedocs hosting.
- Uses the GCC configure/build system rather than bespoke doc generation.

**Risks**

- Toolchain dependencies are heavy; missing TeX packages or Doxygen tooling are common operational failure points.
- The script disables all `lib*` directories except `libstdc++-v3`, which assumes GCC's library naming/layout conventions remain stable.
- Uses `set -e`, so any unexpected nonzero command aborts the whole workflow.

**Test/build signals**

- Positive signals include successful tool checks, configured target build, and populated `DOCSDIR` with `libstdc++` subdirectories plus compressed XML/PDF artifacts.
- Comments note a known failure mode around missing TeX style packages such as `xtab.sty`.
