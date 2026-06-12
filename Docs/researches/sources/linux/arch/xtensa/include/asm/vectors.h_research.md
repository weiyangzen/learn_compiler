# Research: sources/linux/arch/xtensa/include/asm/vectors.h

## Purpose
- Defines the virtual addresses of Xtensa reset, exception, and interrupt vectors, including MMU-v3 remapping rules.

## Important APIs/Data Structures
- `KERNELOFFSET`, `RESET_VECTOR1_VADDR`, `VECBASE_VADDR`, and derived vector-address macros such as `USER_VECTOR_VADDR`, `KERNEL_VECTOR_VADDR`, `DOUBLEEXC_VECTOR_VADDR`, and `DEBUG_VECTOR_VADDR`.

## Control Flow
- If the core has a relocatable `vecbase`, the file derives vector addresses from `VECBASE_VADDR`; otherwise it falls back to fixed `XCHAL_*` vector constants.
- For MMU-v3 spanning-way kernels it remaps kernel offset calculations away from legacy hard-coded addresses.

## Dependencies
- Depends on Xtensa core configuration macros, `asm/kmem_layout.h`, and compile-time vector-address configuration.

## Integration Points
- Consumed by boot and vector-linking code, low-level exception setup, and any code that needs a precise vector virtual address.

## Risks
- Vector addresses are architectural landmines; a bad mapping means exceptions jump into the wrong region before the kernel has a chance to recover.

## Test/Build Signals
- Build signal is correct assembly and linkage of vector sections.
- Runtime signals are successful reset, exception, and debug-vector entry after MMU initialization.
