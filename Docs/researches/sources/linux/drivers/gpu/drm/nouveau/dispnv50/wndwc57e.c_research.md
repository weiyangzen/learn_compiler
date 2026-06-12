# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/wndwc57e.c

## Purpose
- Implements the C57E display window variant, reusing most C37E plumbing while updating image, CSC, LUT, and modifier handling for the newer class.
- Adds FP16 LUT upload formatting and a generation-specific block-linear modifier table.

## Important APIs/Data Structures
- `wndwc57e_image_set()` programs NVC57E image presentation, size, storage, params, DMA context, offset, source, and output dimensions.
- `wndwc57e_csc_clr()` writes an identity CSC matrix; `wndwc57e_csc_set()` writes the atomic state's 12 coefficient words.
- `wndwc57e_ilut()`, `wndwc57e_ilut_set()`, `wndwc57e_ilut_clr()`, `fixedU0_16_FP16()`, and `wndwc57e_ilut_load()` define the input LUT ABI and memory layout.
- `wndwc57e_modifiers[]` lists accepted NVIDIA block-linear variants plus linear layout.
- `struct nv50_wndw_func wndwc57e` selects C57E-specific image/LUT/CSC callbacks and C37E callbacks for the rest.

## Control Flow
- Atomic commit state reaches the callbacks through the shared NV50 display plane framework.
- LUT setup chooses direct 8-bit mode for 256 entries and direct 10-bit mode otherwise, writes a VSS header, converts RGB entries to FP16, and duplicates the final entry for interpolation-compatible memory layout.
- Image programming omits C37E color-space and CSC parameter fields that are not present in this class path, then kicks through the shared C37E update callback.
- Construction delegates to `wndwc37e_new_()` with the C57E function table.

## Dependencies
- Depends on `wndw.h`, `atom.h`, DRM color LUT helpers, `nvif/pushc37b.h`, and `nvhw/class/clc57e.h`.
- Reuses externally defined C37E helpers and display helper callbacks such as `corec37d_ntfy_init`, `base507c_ntfy_wait_begun`, and `base907c_csc`.

## Integration Points
- Bridges C57E-class hardware into the same Nouveau plane lifecycle as C37E while advertising newer modifier support to DRM framebuffer negotiation.
- The LUT load callback is stored in `asyw->xlut.i.load`, so buffer allocation and upload code elsewhere consumes the size and format decisions made here.

## Risks
- The custom fixed-point to FP16 conversion is compact and assumes unsigned U0.16 input; rounding and edge values are easy to regress.
- LUT size includes four 64-bit VSS-header slots plus an extra entry; mismatched allocation would corrupt LUT memory.
- Modifier entries must match hardware block-height/page-kind expectations or userspace framebuffer import can succeed with an unusable layout.

## Test/Build Signals
- Build validates NVC57E method names and shared C37E symbol visibility.
- Runtime signals include correct gamma/LUT output, identity CSC after clear, scanout with linear and block-linear buffers, and no DMA push failures.
