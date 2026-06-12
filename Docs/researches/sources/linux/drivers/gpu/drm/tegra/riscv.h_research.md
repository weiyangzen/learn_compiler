# Research: sources/linux/drivers/gpu/drm/tegra/riscv.h

## Purpose
`riscv.h` declares the small Tegra DRM RISC-V boot helper interface used by engines whose firmware is launched through a bootrom rather than the older Falcon loader.

## Important APIs/data structures
`struct tegra_drm_riscv_descriptor` stores manifest, code, and data offsets plus code/data sizes. `struct tegra_drm_riscv` stores caller-initialized `dev` and `regs` plus bootloader and OS descriptors. The declared functions are `tegra_drm_riscv_read_descriptors()` and `tegra_drm_riscv_boot_bootrom()`.

## Control flow
The header has no executable logic. It defines the expected sequence: initialize `dev` and `regs`, read descriptors from device tree, then boot a selected descriptor using an image base address and GSCID.

## Dependencies
The header relies on surrounding kernel includes for `u32`, `phys_addr_t`, `struct device`, and `void __iomem`. The implementation is in `riscv.c`.

## Integration points
`nvdec.c` embeds this structure for Tegra234 NVDEC, reads descriptors at probe time, and boots bootloader/OS descriptors during runtime resume.

## Risks
Descriptor sizes are present in the structure but not filled by the current `riscv.c` property reader, so callers should not assume they are valid unless future code populates them. The caller owns validation of image base and carveout sizing beyond the offset reads.

## Test/build signals
Build coverage comes from compiling RISC-V-capable NVDEC support. Runtime validation includes descriptor property reads and successful bootrom PASS status when NVDEC resumes.
