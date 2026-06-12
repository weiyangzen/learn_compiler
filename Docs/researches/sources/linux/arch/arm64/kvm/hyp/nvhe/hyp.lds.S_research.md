# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/hyp.lds.S

## Purpose
This linker script defines the section layout for the partially linked nVHE EL2 image. Its main job is to preserve a stable ordering and alignment for text, rodata, percpu, tracing metadata, BSS, and data before the final kernel link.

## Important APIs/data structures
- Uses `HYP_SECTION()` and `BEGIN_HYP_SECTION()/END_HYP_SECTION()` macros to prefix and collect `.hyp*` sections consistently.
- Aligns the tracing `.event_ids` section and `.data..percpu` to `PAGE_SIZE`.
- Pulls in percpu content through `PERCPU_INPUT(L1_CACHE_BYTES)`.

## Control flow
- This is declarative rather than executable: sections are emitted in a fixed order, with optional tracing metadata inserted before percpu data and page alignment enforced where needed.

## Dependencies
- Depends on architecture linker macros from `asm/hyp_image.h`, generic linker helpers from `asm-generic/vmlinux.lds.h`, and cache/page size constants.
- Its symbol and section naming conventions are consumed by build-time relocation tooling such as `gen-hyprel.c`.

## Integration points
- The layout here determines what `setup.c`, `mm.c`, and assembly code consider to be text, rodata, bss, and percpu ranges when remapping the hyp image.
- The page alignment for `.data..percpu` is specifically called out as required for consistent behavior once the image is linked into `vmlinux`.

## Risks
- Reordering or misaligning sections would break runtime remapping assumptions and could invalidate percpu or tracing layouts.
- Optional tracing content changes the image layout, so all range symbols and relocation logic must tolerate both tracing-enabled and tracing-disabled builds.

## Test/build signals
- The script is compiled conditionally with `CONFIG_NVHE_EL2_TRACING` gates, which is the main build signal that the layout changes with tracing support.
- The comments about page alignment are effectively part of the ABI between the partial link and final `vmlinux` link.
