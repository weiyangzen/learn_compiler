# Research: sources/linux/arch/nios2/mm/Makefile

## Purpose
This Makefile controls which objects are compiled for the local architecture subtree, adding `cacheflush.o`, `dma-mapping.o`, `extable.o`, `fault.o`, `init.o`, `ioremap.o` to the build.

## Important APIs/Data Structures
- Kbuild object lists add build products like `cacheflush.o`, `dma-mapping.o`, `extable.o`, `fault.o`, `init.o`, `ioremap.o`.

## Control Flow
- Kbuild evaluates the object assignments top-to-bottom and appends `cacheflush.o`, `dma-mapping.o`, `extable.o`, `fault.o`, `init.o`, `ioremap.o` when their guards match the active configuration.

## Dependencies
- This file has minimal explicit dependencies and instead relies on the generic kernel interfaces that include or invoke it.

## Integration Points
- This file implements the runtime side of the MM headers in `sources/linux/arch/nios2/include/asm/`, especially page, pgtable, TLB, and uaccess definitions.
- It also interacts with Nios II exception and setup code in `sources/linux/arch/nios2/kernel/`, because faults and address-space transitions cross the kernel/MM boundary.

## Risks
- A wrong object list or exported-header entry can silently drop required code or publish the wrong ABI surface to downstream builds.
- Configuration mistakes here tend to appear as link failures, missing symbols, or architecture features that compile out unexpectedly.

## Test/Build Signals
- A successful build should compile or at least schedule objects like `cacheflush.o`, `dma-mapping.o`, `extable.o`, `fault.o`, `init.o`, `ioremap.o` from this manifest.
