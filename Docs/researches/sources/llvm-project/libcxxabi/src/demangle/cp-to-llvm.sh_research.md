# Research: sources/llvm-project/libcxxabi/src/demangle/cp-to-llvm.sh

## Purpose
`cp-to-llvm.sh` synchronizes the canonical libc++abi demangle files into LLVM's demangle include tree. It copies the shared core headers and README, and also copies demangle test-case data into LLVM's testing include directory.

## Important APIs/Data Structures
The script defines `HDRS` as `ItaniumDemangle.h ItaniumNodes.def StringViewExtras.h Utility.h` and `TEST_HDRS` as `DemangleTestCases.inc`.

`LLVM_DEMANGLE_DIR` is taken from the first argument, or defaults to a monorepo-relative `../../../llvm/include/llvm/Demangle`. `LLVM_TESTING_DIR` is set to the sibling `../Testing/Demangle` path when using the default layout, with a fallback to `../../../llvm/include/llvm/Testing/Demangle`.

The `copy_files src dst hdrs` shell function copies `README.txt`, makes it read-only, then rewrites each listed file with a generated "Do not edit" first-line banner before making it read-only.

## Control Flow
The script starts with `set -e`, changes to its own directory, resolves destination directories, and exits with an error if either the demangle destination or testing destination does not exist.

It prompts interactively before overwriting files. Only a `y` or `Y` answer runs `copy_files` for the demangle headers and then for `../../test/DemangleTestCases.inc`.

Inside `copy_files`, each header is removed from the destination, transformed through `sed` to replace the first banner lines, written to the destination, and marked non-writable with `chmod -w`.

## Dependencies
The script depends on Bash, `cp`, `chmod`, `rm`, `cut`, and `sed`. It assumes the repository layout around `libcxxabi/src/demangle`, `libcxxabi/test`, and LLVM's include tree.

It depends on source files named in `HDRS`, `README.txt`, and `../../test/DemangleTestCases.inc` existing relative to the demangle directory.

## Integration Points
This is the operational link between libc++abi's canonical demangler sources and LLVM's copied demangler headers. It is referenced by source comments and the demangle README as the expected sync mechanism after core demangler changes.

The generated LLVM copies are marked read-only and receive a banner instructing developers not to edit them directly.

## Risks
The script deliberately overwrites destination files after confirmation. Any LLVM-side local edits to the copied core demangler files or demangle test data can be lost.

The default path logic is monorepo-specific. Running from unusual source layouts requires passing an explicit LLVM demangle directory and still having the testing directory available.

The interactive `read -p` prompt makes the script unsuitable for unattended automation unless stdin is controlled. The `cd $(dirname $0)` expression is not quoted, so paths containing spaces would be fragile.

## Test/Build Signals
A successful run prints `Copying ...` messages for each header and exits without directory errors. Build validation happens downstream when LLVM compiles the copied demangle headers and runs LLVM Demangle tests. File mode and generated banner changes are visible in the destination tree after sync.
