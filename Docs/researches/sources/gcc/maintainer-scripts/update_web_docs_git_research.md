# Research: sources/gcc/maintainer-scripts/update_web_docs_git

**Purpose**

- Regenerates GCC web-hosted documentation from Texinfo, man-page, and Sphinx sources in a Git checkout.
- Publishes the results into the `onlinedocs` web tree, optionally for a specific release subdirectory.

**Important APIs/data structures**

- Key variables: `MANUALS`, `BUGURL`, `WWWBASE`, `WWWBASE_PREFORMATTED`, `WWWPREPROCESS`, `SPHINX_VENV`, `DOCSDIR`, and `WORKDIR`.
- External tools: `git`, `makeinfo`, `texi2dvi`, `texi2pdf`, `dvips`, `tar`, `groff`, `mandoc`, `make`, and Sphinx.
- Generated support files include `docs-sources.tar`, `gcc-vers.texi`, and `libquadmath-vers.texi`.

**Control flow**

- Parses optional `-r release` and `-d subdir`.
- Clones either `master` or `releases/gcc-<release>` into a temporary work tree and removes `.git`.
- Deletes most non-documentation files to keep the documentation source bundle focused.
- Generates version include files from `BASE-VER`, `DEV-PHASE`, and configured bug URLs.
- Iterates over the manual list, generating HTML tarballs, DVI/PS, and PDF outputs where source `.texi` files exist.
- Converts COBOL man pages to HTML/PDF.
- Builds JIT and libgdiagnostics docs with Sphinx as special cases.
- Applies HTML filename/reference fixes and then copies results into the web docs tree.

**Dependencies**

- Requires GCC Git access plus Texinfo, TeX, PostScript tooling, Sphinx, groff, and mandoc.
- Assumes GCC web-server directory layout and preprocess tooling under `/www/gcc`.

**Integration points**

- Connects the source tree to the public `gcc.gnu.org/onlinedocs` publishing path.
- Reads both classic Texinfo docs and newer Sphinx-based documentation within the GCC tree.

**Risks**

- Large operational surface: heterogeneous doc toolchains, release-vs-master branching, and direct publication paths.
- The aggressive `find ... | xargs rm -f` pruning step is safe only because it happens inside a disposable clone.
- Sphinx build failures for JIT/libgdiagnostics are explicitly tolerated with `|| true`, so partial doc regressions can slip through.

**Test/build signals**

- Success yields per-manual HTML/PDF/PS artifacts, `docs-sources.tar`, and populated directories under the target onlinedocs path.
- Failures typically come from missing doc tools, Texinfo include issues, or absent source manuals for a chosen branch.
