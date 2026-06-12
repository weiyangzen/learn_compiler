# Research: sources/linux/arch/m68k/include/asm/Kbuild

## Purpose
This Kbuild fragment tells the m68k header-install and generated-header pipeline which `asm` headers are architecture-generated versus borrowed from generic implementations. It is purely build metadata.

## Important APIs/Data Structures
`generated-y += syscall_table.h` marks the syscall table header as generated during the build. The `generic-y` list maps `extable.h`, `kvm_para.h`, `mcs_spinlock.h`, `ring_buffer.h`, `spinlock.h`, and `text-patching.h` to generic header providers instead of m68k-local copies.

## Control Flow
There is no runtime control flow. During kernel build and header export, Kbuild reads these variables and decides whether to emit a generated file or wire in the generic header.

## Dependencies
This file depends on the kernel Kbuild system understanding `generated-y` and `generic-y`. It also depends on the corresponding generic headers and the generator that emits `syscall_table.h`.

## Integration Points
It integrates with `make headers_install`, the arch include tree, and any m68k source that includes these `asm/*` headers. The file is also part of keeping arch-private and generic interfaces aligned.

## Risks
Wrong entries here can silently redirect includes to the wrong implementation or leave generated headers missing. Because this file is tiny, drift is easy to overlook during refactors.

## Test/Build Signals
The only direct signals are build-time: successful generation of `syscall_table.h`, successful header export, and successful compilation of m68k sources that include the mapped headers.
