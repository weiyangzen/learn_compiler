# Research: sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2_security.c

## Purpose

This file implements the Gaudi2 accelerator driver's register-level security setup for the HabanaLabs subsystem. Its main job is to program two complementary protection mechanisms during device bring-up:

- protection-bit maps that decide which MMIO registers are secure versus user-accessible
- range registers (LBW, HBW, and MMU) that block access to sensitive address windows

It also provides the companion error-handling path that acknowledges protection-bit violations and formats security fault diagnostics for logging.

## Important APIs and Data Structures

### Public entry points

- `int gaudi2_init_security(struct hl_device *hdev)`: top-level initialization entry point. It programs protection bits first, then range registers.
- `void gaudi2_ack_protection_bits_errors(struct hl_device *hdev)`: walks the same protected block families later to acknowledge and clear protection-bit fault state.
- `void gaudi2_write_rr_to_all_lbw_rtrs(struct hl_device *hdev, u8 rr_type, u32 rr_index, u64 min_val, u64 max_val)`: helper exported within the driver for broadcasting one LBW range-register configuration across all relevant routers.
- `void gaudi2_pb_print_security_errors(struct hl_device *hdev, u32 block_addr, u32 cause, u32 offended_addr)`: converts hardware fault-cause bits into a rate-limited log message.

### Core local structures

- `struct rr_config`: carries one range-register programming request (`min`, `max`, `index`, `type`) into generic block-duplication helpers.
- `struct gaudi2_atypical_bp_blocks`: describes blocks whose global-security bitmap layout is irregular, used here for Sync Manager object protection.
- `struct gaudi2_tpc_pb_data`, `struct gaudi2_tpc_arc_pb_data`, `struct gaudi2_ack_pb_tpc_data`: small iterator payloads passed through `gaudi2_iterate_tpcs`.

### Static register maps

The bulk of the file is a large catalog of static register-base arrays and unsecured-register allowlists/ranges for many Gaudi2 hardware blocks: SFT, HIF, RTR, HMMU, CPU, KDMA, PDMA, EDMA, MME, TPC, SRAM, Sync Manager, PSOC, PMMU, PLLs, PCIe, thermal sensors, ARC farms, XBAR, NIC, rotators, and HBM-related blocks. These arrays are the declarative input to generic helpers such as `hl_init_pb`, `hl_init_pb_ranges`, `hl_ack_pb`, and their masked/single-dcore variants.

### Key helper APIs consumed from elsewhere

- `hl_init_pb*` / `hl_ack_pb*`: generic protection-bit initialization and acknowledge helpers.
- `hl_init_pb_ranges*`: range-based variant for unsecured subranges rather than single registers.
- `hl_secure_block`, `hl_unsecure_register`, `hl_unsecure_registers`, `hl_config_glbl_sec`: build and write per-block global security bitmaps.
- `gaudi2_iterate_tpcs`, `gaudi2_init_blocks`: Gaudi2-specific iteration/broadcast helpers.
- `WREG32`, `RREG32`-style register IO conventions and `dev_err*` logging macros from the kernel driver environment.
- `hdev->asic_funcs->scramble_addr(...)`: converts HBM addresses before writing HMMU-side range registers.

## Control Flow

### Initialization path

`gaudi2_init_security()` is the main entry point. It calls:

1. `gaudi2_init_protection_bits()`
2. `gaudi2_init_range_registers()`

If protection-bit setup fails, range registers are not programmed.

### Protection-bit setup

`gaudi2_init_protection_bits()` is the dominant routine in the file. It iterates block family by block family and invokes the generic HabanaLabs protection helpers with the correct topology:

- shared singletons such as CPU IF, KDMA, PMMU, PCIe
- per-dcore replicated blocks using `DCORE_OFFSET`
- per-instance replicated blocks such as HIF, RTR, SRAM banks, rotators
- masked topologies whose presence is SKU-dependent, using masks from `hdev->asic_prop`

The function mixes several strategies:

- full-block protection where no unsecured user registers are listed
- protection plus explicit unsecured register lists
- protection plus unsecured register ranges for ARC/QMAN-style windows
- conditional skipping when firmware security is enabled, because some blocks are instead protected by privileged range registers

Several blocks require special handling:

- TPC security is built dynamically in `gaudi2_init_pb_tpc()` because tensor, SRF, and lock-value registers are repeated with computed strides.
- TPC ARC ranges are handled separately by `gaudi2_init_pb_tpc_arc()`.
- Sync Manager object protection is atypical and implemented manually in `gaudi2_init_pb_sm_objs()`, which creates a bitmap, clears bits for allowed SOB/MON objects beyond reserved ranges, writes DCORE0 selectively, then opens the corresponding windows fully on DCORE1-3.
- PSOC global configuration injects one user-accessible scratchpad register derived from `engine_core_interrupt_reg_addr`; if that address is outside the expected scratchpad window the code logs an error.

### Range-register setup

`gaudi2_init_range_registers()` delegates to three domains:

- `gaudi2_init_lbw_range_registers()`
- `gaudi2_init_hbw_range_registers()`
- `gaudi2_init_mmu_range_registers()`

LBW and HBW programming use `struct rr_config` plus broadcast helpers:

- `gaudi2_write_lbw_range_register()` encodes short/long and secure/privileged LBW ranges into register fields and writes min/max words.
- `gaudi2_write_hbw_range_register()` does the equivalent for HBW ranges, splitting low/high pieces across registers.
- `gaudi2_write_rr_to_all_lbw_rtrs()` and `gaudi2_write_hbw_rr_to_all_mstr_if()` validate indices, then broadcast the encoded range to all SFT, DCORE router, and PCIe masters that implement the given RR bank.

The secure LBW configuration reserves ranges for NIC configuration blocks, TPC debug, PCIe MSIX doorbells, and optionally PSOC configuration when firmware security is disabled. HBW currently protects one short range covering SPI flash through multiple PSOC/firmware SRAM regions. MMU setup programs HMMU secure ranges so the firmware/driver-reserved HBM window is blocked, using scrambled addresses and only touching enabled HMMUs.

### Error acknowledge and reporting

`gaudi2_ack_protection_bits_errors()` mirrors the initialization topology. It walks essentially the same block graph and calls the matching `hl_ack_pb*` helper for each protected family, with the same conditional mask logic. The intent is to scan for latched security violations, print them through lower-level helpers, and clear the status so subsequent errors are visible.

`gaudi2_pb_print_security_errors()` is the final formatter for protection-bit violations. It decodes cause bits such as `APB_PRIV_RD`, `APB_SEC_WR`, and unmapped accesses into a readable string and emits a rate-limited kernel error.

## Dependencies

### Direct includes

- `"gaudi2P.h"`
- `"../include/gaudi2/asic_reg/gaudi2_regs.h"`

These headers provide the device model, helper prototypes, topology constants, and the very large generated register-address namespace (`mm...` symbols and bit masks) used throughout the file.

### Runtime dependencies

- Linux kernel memory allocation and utility APIs: `kzalloc_objs`, `kcalloc`, `kfree`, `memset`, `ARRAY_SIZE`, `BIT`, `FIELD_GET`
- Device state in `struct hl_device`, especially:
  - `hdev->asic_prop` for feature masks, firmware-security state, DRAM layout, interrupt scratchpad address
  - `hdev->asic_funcs` for address scrambling
  - `hdev->dev` for logging
- Hardware-topology constants such as `NUM_OF_DCORES`, `NUM_OF_HMMU_PER_DCORE`, `NIC_NUMBER_OF_MACROS`, `DCORE_OFFSET`, and many per-block instance offsets

## Integration Points

- Device initialization: `gaudi2_init_security()` is part of Gaudi2 ASIC bring-up and must run after enough device information is populated in `hdev->asic_prop` but before exposing user-facing execution paths.
- Fault management: `gaudi2_ack_protection_bits_errors()` fits into interrupt handling, error polling, or reset/recovery flows that need to clear security violations.
- Shared security infrastructure: this file is a Gaudi2-specific policy layer on top of generic HabanaLabs protection helpers. The generic layer provides the mechanics; this file supplies the allowed-register policy and hardware topology.
- Firmware policy coordination: multiple branches depend on `fw_security_enabled`, so the file assumes a contract with firmware about whether PSOC/CPU/XFT/thermal access is enforced via firmware-owned privileged ranges or driver-programmed protection bits.

## Risks

- The file is heavily table-driven and topology-specific. Incorrect register arrays, offsets, or masks can silently overexpose secure registers or overrestrict legitimate user paths.
- `gaudi2_init_protection_bits()` accumulates return codes with bitwise OR. That preserves failure/non-failure but loses the first concrete error source, which can make diagnosis harder.
- The security model depends on matching hardware replication topology exactly. If a SKU, fuse option, or future stepping changes block presence and the masks are wrong, writes may target absent hardware or skip required blocks.
- The TPC and Sync Manager special cases perform manual bitmap construction. These are more error-prone than the generic helper paths because they rely on computed strides and bit positions.
- Conditional behavior under `fw_security_enabled` creates two security configurations. Regressions can appear only in one mode if firmware and driver assumptions drift apart.
- `gaudi2_pb_print_security_errors()` compresses all causes into one formatted line. Useful detail exists, but the function does not enrich the log with block-type context, so downstream debugging still requires matching block addresses to the static arrays in this file or related register maps.

## Test/Build Signals

- Build signal: this is ordinary kernel C code gated by the Gaudi2 driver build. Compile success primarily validates symbol availability for the enormous register namespace and helper API contracts.
- There are no unit tests in this file. Confidence comes from successful kernel build plus hardware validation.
- Practical runtime signals for correctness:
  - `gaudi2_init_security()` returns zero during bring-up
  - expected user queues and engines remain functional after initialization
  - no unexpected `dev_err` logs about invalid RR types/indices or PSOC interrupt scratchpad mismatches
  - `gaudi2_ack_protection_bits_errors()` does not surface recurring unexpected violations during normal workloads
  - deliberate negative testing of forbidden register access yields `gaudi2_pb_print_security_errors()` output with the expected cause bits
- Because the policy is mostly declarative, regressions are likely to manifest as either boot-time access failures or security-fault logs during queue setup, engine programming, ARC interaction, NIC control, or reset flows.
