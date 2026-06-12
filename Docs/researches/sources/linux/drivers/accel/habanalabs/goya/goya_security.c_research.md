# Research: sources/linux/drivers/accel/habanalabs/goya/goya_security.c

## Purpose
This file programs Goya's device-side security model during ASIC bring-up. It defines which LBW/HBW address ranges are treated as protected and then clears per-register protection bits for specific MME, DMA, and TPC register blocks so only explicitly whitelisted control registers remain writable through the device's internal access paths.

## Important APIs/data structures
- `goya_pb_set_block(struct hl_device *hdev, u64 base)`: helper that zeroes the 128-byte protection-bit tail associated with one 4 KB register block, effectively marking the whole block protected before finer-grained exceptions are written back.
- `goya_init_mme_protection_bits()`: whitelists MME control, queue-manager, command-queue, debug, and ECO registers after first protecting related ECC, router, and regulator blocks.
- `goya_init_dma_protection_bits()`: repeats the same pattern for DMA queue managers and DMA channels 0 through 4.
- `goya_init_tpc_protection_bits()`: applies the pattern across TPC0-TPC7, including CFG, QM, and CMDQ register families.
- `goya_init_protection_bits()`: top-level per-register protection-bit initializer. It protects large static blocks first, documents the bit-addressing scheme, then delegates to the MME/DMA/TPC helpers.
- `goya_init_security()`: top-level security-range initializer exported to the rest of the driver. It configures DMA/MME/TPC host-memory and register-space range-hit tables, then calls `goya_init_protection_bits()`.
- `goya_ack_protection_bits_errors()`: exported but currently empty placeholder for acknowledging protection-bit violations.
- Key external state/macros:
  - `struct hl_device` and `struct goya_device` provide device context and the `hw_cap_initialized` capability bitmap.
  - `WREG32()` is the only side-effect primitive used here; every security decision becomes a 32-bit MMIO register write.
  - `CFG_BASE`, `PROT_BITS_OFFS`, `DRAM_PHYS_BASE`, `DMA_MACRO_LBW_RANGE_BASE_R_MASK`, `HW_CAP_MMU`, and the hundreds of `mm...` register symbols come from included Goya headers.

## Control flow
- `goya_init_security()` starts by deriving low/high DRAM address parts and precomputing fourteen LBW protected ranges that correspond to register windows.
- It enables all DMA macro range-hit blocks, then conditionally tightens host protection when `HW_CAP_MMU` is absent by programming HBW range slot 0 to cover host memory.
- It programs HBW range slot 1 to protect the device DRAM aperture and writes all LBW protected register ranges into DMA macro range tables.
- It mirrors the same host and DRAM protection scheme into every MME router and every TPC router/non-router instance by writing their LBW/HBW range-hit, base, and mask registers one block at a time.
- After range programming is complete, `goya_init_security()` calls `goya_init_protection_bits()`.
- `goya_init_protection_bits()` first protects broad static register regions such as PCI, SRAM banks/routers, PCIe blocks, `TPC0_NRTR`, and `TPC_PLL`. It then writes a one-off bit mask for `mmTPC_PLL_CLK_RLX_0` and delegates to the MME, DMA, and TPC-specific helpers.
- Each of `goya_init_mme_protection_bits()`, `goya_init_dma_protection_bits()`, and `goya_init_tpc_protection_bits()` follows the same pattern:
  - Call `goya_pb_set_block()` on a block base to mark an entire 4 KB register page protected.
  - Compute `pb_addr`, `word_offset`, and a bit `mask` from selected register addresses.
  - Write `~mask` to the protection-bit word so only the enumerated registers remain unprotected within an otherwise protected page.
- `goya_pb_set_block()` itself converts a block base to its protection-bit region and walks 32-bit words until the page tail is exhausted.
- `goya_ack_protection_bits_errors()` currently has no behavior, so this file only initializes policy and does not implement recovery.

## Dependencies
- Depends on `goyaP.h` for device types, capability flags, address constants, and the `WREG32()` MMIO helper.
- Depends on `../include/goya/asic_reg/goya_regs.h` for the dense register-symbol namespace used to build range tables and bit masks.
- Relies on common kernel bit helpers such as `lower_32_bits()` and `upper_32_bits()`.
- Assumes other bring-up code has already mapped MMIO space and populated `hdev->asic_specific`.

## Integration points
- Called by Goya initialization code through the exported `goya_init_security()` symbol; this is the file's primary integration point into the ASIC bring-up sequence.
- Its register policy shapes how DMA engines, MME routers, and TPC routers are allowed to touch host memory, DRAM, and internal register windows, so later queue-manager and execution code implicitly depends on these settings.
- The `HW_CAP_MMU` check ties this file to the device-capability discovery path; MMU enablement changes which host range protections are installed.
- `goya_ack_protection_bits_errors()` is an obvious hook point for future interrupt/error handling, but it is not yet wired to any acknowledgment logic here.

## Risks
- The file is almost entirely hard-coded register lists and masks. A bad symbol, stale ECO address, or missed register during ASIC revisions can silently overexpose or overblock hardware access.
- The protection-bit convention is inverted in practice: pages are first zeroed, then selective registers are reopened with `~mask`. That is easy to misread and easy to break during maintenance.
- `goya_init_security()` duplicates near-identical range programming across six MMEs and eight TPCs. Manual repetition increases the chance of copy/paste divergence.
- `goya_ack_protection_bits_errors()` being empty means violations may need to be handled elsewhere; if callers expect acknowledgment here, faults could remain latched.
- The code special-cases non-MMU configurations. Any mismatch between capability detection and actual address-translation state can leave host memory incorrectly exposed or blocked.

## Test/build signals
- Build-time signals are strong because the file directly references a very large set of generated `mm...` symbols; register-header drift will fail compilation quickly.
- Runtime validation is mostly indirect: successful boot and functional DMA/MME/TPC access paths imply the whitelist is not overly restrictive, while protection faults or blocked engines would surface during early bring-up.
- The detailed comment in `goya_init_protection_bits()` describing the protection-bit address layout is a useful review signal; any future refactor that changes `pb_addr`, `word_offset`, or bit calculations should preserve that mapping exactly.
- There are no local assertions, logs, or self-tests in this file, so regressions are likely to appear only as hardware initialization failures or permission faults elsewhere in the driver.
