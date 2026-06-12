# Research: sources/linux/drivers/gpu/drm/tegra/firewall.c

## Purpose
`firewall.c` validates userspace-submitted host1x command streams before they are sent to a Tegra DRM engine. Its main job is to reject command buffers that write unapproved IOVA values into address registers or switch to invalid host1x classes.

## Important APIs/data structures
The public entry point is `tegra_drm_fw_validate()`. Internal state is held in `struct tegra_drm_firewall`, which tracks the submit data, client, command data array, current word position, end word, and current class. It depends on `struct tegra_drm_submit_data`, `struct tegra_drm_mapping`, and client ops `is_addr_reg()` and `is_valid_class()`.

## Control flow
Validation walks command words from `start` to `start + words`. It decodes host1x opcodes including `SETCLASS`, `INCR`, `NONINCR`, `MASK`, `IMM`, `SETPYLD`, `INCR_W`, and `NONINCR_W`. Register-writing opcodes consume following payload words and call class-specific `is_addr_reg()` for each target offset. If a register is an address register, the payload must fall within one of the submit's used mappings. Immediate writes to address registers are rejected. Wide opcodes require a prior `SETPYLD`.

## Dependencies
The file depends on local DRM submit structures, UAPI class values, Linux bit iteration for masks, and per-engine register knowledge supplied by client ops. It logs violations with `dev_warn()`.

## Integration points
Engine clients such as GR2D and GR3D define address-register bitmaps and expose `is_addr_reg()`/`is_valid_class()` hooks. The submit path calls this validator before job submission, and the current job class may be updated by validated `SETCLASS` opcodes.

## Risks
Firewall correctness depends on each engine accurately classifying all address registers. Missing an address register in a client bitmap can allow userspace to program unchecked addresses. Conversely, over-classification can reject valid non-address commands. The range check treats an address word as valid if it lies between `iova` and `iova_end`; hardware fields with shifted, split, or high-bit address encodings need matching client semantics.

## Test/build signals
Useful tests submit legal command streams with mapped BO addresses and illegal streams with unmapped addresses, bad classes, missing `SETPYLD`, immediate address writes, and unsupported opcodes. Runtime warnings identify the rejected opcode and word index.
