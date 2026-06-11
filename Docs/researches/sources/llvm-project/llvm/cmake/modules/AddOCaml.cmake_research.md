# Research: sources/llvm-project/llvm/cmake/modules/AddOCaml.cmake

Source group: `group-006142-efdf5d849610`
Grouped report: `Docs/researches/groups/group-006142-efdf5d849610_research.md`

## `sources/llvm-project/llvm/cmake/modules/AddOCaml.cmake`
- Purpose: defines `add_ocaml_library` for building LLVM OCaml bindings from `.ml/.mli` plus optional C stubs, documentation, install artifacts, and intermediate copy-to-build-area steps.
- Important symbols/configuration: arguments `OCAML`, `OCAMLDEP`, `C`, `CFLAGS`, `PKG`, `LLVM`, `NOCOPY`; target properties `OCAML_FLAGS`, `OCAML_ODOC`, `OCAML_OUTPUTS`; custom targets `ocaml_<name>`, `ocaml_all`, `ocaml_make_directory`.
- Dependencies/integration: assumes `FindOCaml` populated `OCAMLFIND`, `HAVE_OCAMLOPT`; uses `explicit_map_components_to_libraries`, LLVM include/library dirs, `get_subproject_title`; integrates with LLVM libs either via `-lLLVM` or explicit component/system libs and installs into `${LLVM_OCAML_INSTALL_PATH}` and `${LLVM_LIBRARY_DIR}/ocaml/llvm/`.
- Risks/study notes: command construction is string-heavy and path/rpath sensitive; `HAVE_OCAMLOPT` probe appears to invoke `ocamlc -version` twice rather than `ocamlopt`, so native-code capability detection is worth double-checking. The module excludes some build artifacts from install by extension filtering, so binding packaging behavior should be traced from `install_files`/`install_shlibs`.
