# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/wndwca7e.c

## Purpose
- Implements the CA7E display window variant, using physical surface-address methods instead of the older context-DMA handle methods.
- Provides CA7E-specific image, input LUT, and notifier programming while reusing C37E/C57E common behavior for the remaining plane operations.

## Important APIs/Data Structures
- `wndwca7e_image_set()` writes 64-bit ISO surface address parts, kind/target/enable bits, present control, size, storage, params, planar storage, and source/output rectangles.
- `wndwca7e_image_clr()`, `wndwca7e_ilut_clr()`, and `wndwca7e_ntfy_clr()` disable hardware surfaces by clearing enable fields.
- `wndwca7e_ilut_set()` binds the ILUT by physical address and writes ILUT control; `wndwca7e_ntfy_set()` computes notifier physical address from `disp->sync->offset` plus atomic state offset.
- `wndwca7e_modifiers[]` lists block-linear variants for multiple bytes-per-pixel classes and linear layout.
- `struct nv50_wndw_func wndwca7e` wires CA7E-specific address-based callbacks into the common NV50 window lifecycle.

## Control Flow
- The atomic plane framework invokes callbacks from the function table during commits.
- Image set chooses block-linear or pitch surface kind from `asyw->image.kind`, splits offsets with `upper_32_bits()` and `lower_32_bits()`, then emits address, presentation, geometry, and scaling methods.
- Notifier set derives the notifier address from display sync memory, enables it, and programs awaken mode.
- Construction again delegates to `wndwc37e_new_()`.

## Dependencies
- Depends on `wndw.h`, `atom.h`, `nvif/pushc97b.h`, `nvhw/class/clca7e.h`, and Nouveau BO/display state.
- Reuses C37E acquire/release/blend/update and C57E LUT/CSC preparation helpers.

## Integration Points
- Integrates a newer hardware addressing model into the existing `nv50_wndw_func` plane abstraction.
- Modifier exposure affects DRM framebuffer import and scanout eligibility for CA7E windows.

## Risks
- Physical address programming changes the failure mode from bad context DMA handles to bad address/kind/target fields.
- Address low fields are shifted by four, so alignment assumptions are critical for ISO, ILUT, and notifier buffers.
- The modifier table distinguishes bytes-per-pixel classes; an incomplete table can reject valid buffers or accept invalid ones.

## Test/Build Signals
- Build validates NVCA7E macro names and cross-generation helper visibility.
- Runtime signals include working scanout, LUT updates, notifier wakeups, and support for the advertised modifier set on CA7E hardware.
