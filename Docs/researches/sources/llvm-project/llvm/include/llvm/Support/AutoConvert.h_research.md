# Research: sources/llvm-project/llvm/include/llvm/Support/AutoConvert.h

Source group: `group-006231-f0ab3c151219`
Grouped report: `Docs/researches/groups/group-006231-f0ab3c151219_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/AutoConvert.h`
Wraps z/OS ASCII/EBCDIC auto-conversion and file-tagging facilities, exposing C hooks and C++ helpers guarded by `__MVS__`. Dependencies include `_Ccsid.h`, `Twine`, `Error`, and system errors; the integration role is platform-specific I/O correctness for text/binary tagging on z/OS. Risks are heavily conditional semantics: on non-z/OS builds most helpers become no-op success/falsy stubs, so callers must not assume conversion actually occurred.
