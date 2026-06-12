# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/sif_rtr_ctrl_4_regs.h

## Purpose
This header is an auto-generated MMIO register map for the Gaudi `SIF_RTR_CTRL_4` hardware block, identified as an `RTR_CTRL` instance. It does not implement logic itself; it provides symbolic names for fixed register addresses used by driver code to program routing, scrambling, rate limiting, end-to-end traffic generation/counters, and non-linear address translation for one specific SIF router control slice.

## Important APIs/data structures
The file exposes only preprocessor macros, with no functions, structs, or enums.

Key register groups:
- `mmSIF_RTR_CTRL_4_PERM_SEL`: permission or mode-selection register for the block.
- `mmSIF_RTR_CTRL_4_HBM_POLY_H3_*` and `mmSIF_RTR_CTRL_4_SRAM_POLY_H3_*`: polynomial coefficient tables for HBM and SRAM address scrambling/hash behavior.
- `mmSIF_RTR_CTRL_4_SCRAM_SRAM_EN` and `mmSIF_RTR_CTRL_4_SCRAM_HBM_EN`: enable bits for SRAM/HBM scrambling paths.
- `mmSIF_RTR_CTRL_4_RL_HBM_*`, `mmSIF_RTR_CTRL_4_RL_PCI_*`, `mmSIF_RTR_CTRL_4_RL_SRAM_*`: rate-limiter configuration, saturation, reset, timeout, and reduction controls for HBM, PCI, and SRAM traffic classes.
- `mmSIF_RTR_CTRL_4_E2E_*`: end-to-end test or monitoring controls covering enablement, read/write size configuration, and read/write counter preload/wrap/count registers for PCI and HBM paths.
- `mmSIF_RTR_CTRL_4_NL_HBM_SEL_*`, `mmSIF_RTR_CTRL_4_NON_LIN_EN`, `mmSIF_RTR_CTRL_4_NL_SRAM_BANK_*`, `mmSIF_RTR_CTRL_4_NL_*_OFFSET_*`: non-linear mapping selectors, bank routing, and offset tables for SRAM/HBM.

The effective API is the standard driver MMIO access layer elsewhere in the project that reads or writes these addresses.

## Control flow
There is no executable control flow in the header. The implied runtime flow in consuming code is:
1. Select or unlock the router-control context with `PERM_SEL` if required.
2. Program polynomial tables before enabling scrambling on HBM or SRAM.
3. Configure rate-limit thresholds and timeout/reset state for each memory path.
4. Optionally enable and seed E2E traffic/counter registers before collecting count state.
5. Program non-linear mapping banks and offsets, then assert `NON_LIN_EN`.

Because the file is only a register map, ordering guarantees and synchronization must be enforced by the caller.

## Dependencies
- Depends on the C preprocessor only.
- Depends semantically on Gaudi hardware implementing an `SIF_RTR_CTRL_4` register file at the published offsets.
- Depends operationally on external driver helpers that perform MMIO reads/writes and any required polling, barriers, or locking.

## Integration points
- Included by lower-level HabanaLabs Gaudi driver code that needs direct register offsets for this router-control instance.
- Likely paired with common register access helpers, device initialization paths, debug flows, and performance-management code.
- Mirrors the layout of sibling headers for `SIF_RTR_CTRL_5`, `6`, and `7`, which implies higher-level code may parameterize behavior by instance number while switching only the base symbolic namespace.

## Risks
- These are raw addresses with no type safety; writing the wrong register or using the wrong instance header can misconfigure unrelated hardware.
- The auto-generated nature means local edits would be fragile and likely overwritten by regeneration.
- Scrambling, non-linear mapping, and rate-limiter registers are configuration-sensitive; partial programming or wrong ordering can produce hard-to-debug memory-routing failures.
- Counter/reset registers imply stateful behavior; callers must avoid races with concurrent firmware or driver paths.
- The file does not describe field layouts, so consumers must rely on separate bitfield definitions or hardware documentation.

## Test/build signals
- Build signal: successful compilation only proves the macros resolve syntactically; it does not validate register correctness.
- Integration signal: code using this header should compile without undefined-symbol errors when targeting Gaudi driver sources.
- Runtime signal: meaningful validation would require hardware or emulation tests that exercise scrambling setup, rate limiting, E2E counters, and non-linear mapping through MMIO operations and observe expected status/counter behavior.
