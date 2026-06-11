# Research: sources/llvm-project/llvm/cmake/modules/LLVMInstallSymlink.cmake

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/cmake/modules/LLVMInstallSymlink.cmake`
Purpose: install-time helper to create symlinks or copies after `DESTDIR` is known. Important symbol: `install_symlink(name target outdir link_or_copy)`. Dependencies: `GNUInstallDirs`, `CMAKE_COMMAND -E create_symlink/copy`, `CMAKE_INSTALL_PREFIX`, environment `DESTDIR`. Integration role: avoids configure-time path capture for install layouts. Risks: assumes destination directory already exists and does not inspect `execute_process` failure; relative `outdir` is rewritten against install prefix. Study notes: very small, but relevant for packaged tool aliases and relocatable installs.
