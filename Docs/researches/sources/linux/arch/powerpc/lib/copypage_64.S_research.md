# Research: sources/linux/arch/powerpc/lib/copypage_64.S

## Purpose
This file provides the generic 64-bit `copy_page` implementation for PowerPC, including feature-fixup hooks that redirect to a Power7-optimized implementation or enable cache-block zero setup.

## Important APIs/Data Structures
The primary API is the exported `copy_page` symbol. The file also uses feature-fixup sections such as `BEGIN_FTR_SECTION` and `ALT_FTR_SECTION_END_IFCLR`, and accesses the `ppc64_caches` structure for cache block geometry.

## Control Flow
At entry, feature fixups can replace the generic body with a branch to `copypage_power7` when `CPU_FTR_VMX_COPY` is absent/present according to the runtime patching policy. In the generic body, `PAGE_SIZE` is loaded, optional `dcbt`/`dcbz` setup preconditions the destination cache lines when `CPU_FTR_CP_USE_DCBTZ` is set, and the page is then copied in 128-byte strides using a deeply unrolled load/store pipeline. A final epilogue writes the last stride and returns.

## Dependencies
It depends on page-size constants, architecture cache descriptors, and the feature-fixup macro layer.

## Integration Points
`copy_page` is a core MM helper used by page-management code. Its runtime dispatch ties directly into `feature-fixups.c`, and the branch target is the separate `copypage_power7.S` implementation.

## Risks
The optional `dcbz` path assumes the destination can be safely cache-zeroed. Because the function is used in core memory management, any mis-sized stride or bad feature fixup would corrupt whole pages rather than isolated buffers.

## Test/Build Signals
The file is built in `obj64-y` and exports `copy_page`. Its runtime behavior is coupled to feature-fixup patching instead of local unit tests.
