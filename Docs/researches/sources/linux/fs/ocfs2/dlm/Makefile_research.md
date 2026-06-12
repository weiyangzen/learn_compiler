# Research: sources/linux/fs/ocfs2/dlm/Makefile

## Purpose
This Makefile declares the OCFS2 in-kernel DLM object build for the O2CB stack. It controls when `ocfs2_dlm.o` is built and lists the component source objects linked into it.

## Important APIs/Data Structures
- `obj-$(CONFIG_OCFS2_FS_O2CB) += ocfs2_dlm.o` gates the DLM module/object on the O2CB OCFS2 configuration symbol.
- `ocfs2_dlm-objs` composes the final object from `dlmdomain.o`, `dlmdebug.o`, `dlmthread.o`, `dlmrecovery.o`, `dlmmaster.o`, `dlmast.o`, `dlmconvert.o`, `dlmlock.o`, and `dlmunlock.o`.

## Control Flow
- During kernel build, if `CONFIG_OCFS2_FS_O2CB` is enabled, kbuild compiles the listed object files and links them into `ocfs2_dlm.o`.
- If the config symbol is disabled, none of these DLM objects are included through this Makefile.

## Dependencies
- Depends on kbuild conventions for `obj-y`/`obj-m` style variables and composite object lists.
- The listed object files must provide all DLM symbols required by OCFS2 O2CB code and by each other.

## Integration Points
- Integrates the DLM sources with the OCFS2 O2CB build.
- Includes `dlmast.o`, which implements AST/BAST delivery, and object files that define APIs declared in `dlmapi.h` and `dlmcommon.h`.

## Risks
- Omitting a source object from `ocfs2_dlm-objs` can create unresolved symbols or missing runtime functionality.
- Adding a source file without updating this Makefile prevents it from participating in the O2CB build.
- The build gate must stay aligned with the rest of OCFS2's O2CB configuration; otherwise DLM users may build without their implementation.

## Test/Build Signals
- A kernel build with `CONFIG_OCFS2_FS_O2CB` enabled is the direct validation signal.
- Link errors in `ocfs2_dlm.o` indicate missing or mismatched symbols among the listed DLM components.
