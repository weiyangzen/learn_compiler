# Research: sources/linux/drivers/edac/npcm_edac.c

## Purpose
- Implements an EDAC memory-controller driver for Nuvoton NPCM7xx and NPCM8xx SoCs.
- Handles ECC interrupt decoding, optional debugfs-based error injection on NPCM8xx, and platform-specific register-layout differences through data tables.

## Important APIs/Data Structures
- `struct npcm_platform_data`: large per-family descriptor of register offsets, masks, shifts, and injection-related fields.
- `struct priv_data`: per-controller runtime state containing the mapped register base, formatted message buffer, selected platform data, and debugfs injection settings.
- `handle_ce()` / `handle_ue()`: extract address, data, source id, and syndrome, then call `edac_mc_handle_error()`.
- `edac_ecc_isr()`: primary interrupt entry point that checks status, dispatches to CE or UE handlers, and acknowledges the interrupt.
- `force_ecc_error()`: debugfs write handler that waits for controller idle, programs syndrome/writeback state, and forces a write-check cycle.
- Static descriptors `npcm750_edac` and `npcm845_edac`: encode register-layout differences between the two SoC families.

## Control Flow
- `edac_probe()` maps the MMIO resource, creates a regmap, selects family-specific platform data from the OF match table, and refuses to bind if ECC is disabled.
- The driver hard-sets `edac_op_state = EDAC_OPSTATE_INT`, allocates a one-layer `mem_ctl_info`, fills capabilities (`DDR4`, `SECDED`, hardware scrub source), and requests the IRQ.
- `setup_irq()` wires the ISR and programs master/ECC interrupt masks so ECC events reach the CPU while unrelated events remain masked.
- On an interrupt, `edac_ecc_isr()` reads the status register, calls `handle_ce()` or `handle_ue()`, and writes the matching acknowledge bits.
- `handle_ce()` / `handle_ue()` rebuild 32-bit or 64-bit addresses and data depending on SoC generation, derive source ids and syndromes from masked fields, and report the event through EDAC.
- In debug builds on NPCM8xx, `setup_debugfs()` creates knobs for error type, location, bit, and trigger; `force_ecc_error()` converts those settings into the controller's XOR-check-bit injection mechanism.
- `edac_remove()` tears down debugfs, unregisters the EDAC controller, restores interrupt masking, and disables ECC.

## Dependencies
- Uses regmap heavily rather than direct MMIO access.
- Depends on OF matching, platform IRQ/resource helpers, `edac_module.h`, and EDAC debugfs helpers.
- Assumes the LL-level hardware semantics encoded in `struct npcm_platform_data` are correct for each compatible string.

## Integration Points
- OF bindings: `"nuvoton,npcm750-memory-controller"` and `"nuvoton,npcm845-memory-controller"`.
- Integrates with EDAC memory-controller core via `edac_mc_alloc()`, `edac_mc_add_mc()`, and `edac_mc_handle_error()`.
- Debug integration is conditional on `CONFIG_EDAC_DEBUG` and only enabled for NPCM8xx hardware.

## Risks
- `npcm_regmap` is a file-global pointer, which is simple for single-instance systems but could complicate multi-controller scenarios.
- Remove path disables ECC with `regmap_update_bits(..., 0)`, which is stronger than just detaching reporting and may surprise platforms expecting firmware-owned ECC enablement.
- Error injection does bounded validation for bit indices, but still returns success-length on invalid requests after only logging informational text.
- CE/UE handling assumes the status register exposes only one relevant class at a time because the ISR uses `if ... else if`.

## Test/Build Signals
- Debugfs injection support on NPCM8xx provides a concrete validation path without external fault hardware.
- Probe emits explicit failures for missing IRQs, regmap setup issues, and disabled ECC, which are useful bring-up signals.
- Build-time coverage depends on platform-driver, regmap, and OF support; runtime behavior is interrupt-centric rather than poll-based.
