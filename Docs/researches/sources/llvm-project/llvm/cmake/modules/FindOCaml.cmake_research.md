# Research: sources/llvm-project/llvm/cmake/modules/FindOCaml.cmake

Source group: `group-006142-efdf5d849610`
Grouped report: `Docs/researches/groups/group-006142-efdf5d849610_research.md`

## `sources/llvm-project/llvm/cmake/modules/FindOCaml.cmake`
- Purpose: discovers `ocamlfind`, basic OCaml toolchain metadata, and provides a helper to query individual OCaml packages.
- Important symbols/configuration: `OCAMLFIND`, `OCAML_VERSION`, `OCAML_STDLIB_PATH`, `HAVE_OCAMLOPT`; function `find_ocamlfind_package(pkg [OPTIONAL] [VERSION ...])` sets `HAVE_OCAML_<PKG>` and `OCAML_<PKG>_VERSION`.
- Dependencies/integration: uses `FindPackageHandleStandardArgs`; `AddOCaml.cmake` assumes these variables/functions exist.
- Risks/study notes: `HAVE_OCAMLOPT` is set by running `ocamlc -version`, not `ocamlopt`, so the name is potentially misleading from the visible code. Package names are uppercased directly for variable emission, which matters for downstream spelling.
