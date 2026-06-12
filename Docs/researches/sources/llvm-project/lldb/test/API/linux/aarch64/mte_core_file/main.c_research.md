# Research: sources/llvm-project/lldb/test/API/linux/aarch64/mte_core_file/main.c

## Purpose

This C program is a core-file generator for AArch64 MTE LLDB tests. It creates adjacent tagged and untagged mappings, initializes allocation tags in a predictable pattern, and triggers an MTE tag-check fault so the resulting core files can test LLDB tag handling.

## Important APIs/Data Structures

The file uses ACLE MTE intrinsics from `arm_acle.h`: `__arm_mte_ptrdiff`, `__arm_mte_set_tag`, and `__arm_mte_increment_tag`. It uses `prctl(PR_SET_TAGGED_ADDR_CTRL, PR_TAGGED_ADDR_ENABLE | PR_MTE_TCF_SYNC | (0xffff << PR_MTE_TAG_SHIFT), ...)`, `mmap` with `PROT_MTE`, `sysconf(_SC_PAGESIZE)`, and optional `NO_MTE` compilation to generate a non-MTE core.

## Control Flow

When compiled with `NO_MTE`, the program traps immediately. Otherwise it enables tagged address ABI and synchronous MTE faults, maps one tagged page and one untagged page, writes to the untagged page so it appears in the core, verifies the pages are adjacent, then walks the tagged page by 16-byte granules assigning incrementing tags. Finally it writes through `mte_buf + 16` with logical tag `0`, causing a tag mismatch against allocation tag `1`.

## Dependencies

The program depends on an AArch64 compiler with MTE ACLE intrinsic support and flags such as `-march=armv8.5-a+memtag`, Linux MTE `prctl` and `mmap` support, and core-dump settings documented in the header comments. It includes `asm/mman.h`, `sys/mman.h`, `sys/prctl.h`, `stdio.h`, and `unistd.h`.

## Integration Points

The generated core files are consumed by `TestAArch64LinuxMTEMemoryTagCoreFile.py`. Printed addresses document mapping placement during generation, while the tests use fixed addresses from the checked-in cores. Different coredump filters create `core.mte`, `core.mte.notags`, and `core.nomte` scenarios.

## Risks

The tests rely on the tagged page being immediately above the untagged page; if the kernel maps pages differently, generation returns `1`. Core-file contents depend on `/proc/self/coredump_filter`, resource limits, kernel MTE support, and compiler behavior. Regenerating on another system can change addresses and require test updates.

## Test and Build Signals

Build signals are successful compilation with `-march=armv8.5-a+memtag` for MTE and `-DNO_MTE` for the no-MTE core. Runtime generation should print adjacent `mte_buf` and `buf` addresses, then terminate via the intended synchronous tag fault.
