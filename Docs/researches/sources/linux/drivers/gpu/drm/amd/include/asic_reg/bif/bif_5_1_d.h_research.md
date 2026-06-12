# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_d.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_7517d42a2b5f_0001: lines 1-2976
- chunk_cae5cd1f26aa_0002: lines 2977-3577

## Synthesized Findings

### chunk_7517d42a2b5f_0001 lines 1-2976

# Chunk Research: chunk_7517d42a2b5f_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_d.h`
Line range: 1-2976

## Scope

This chunk is the first 2,976 lines of the AMDGPU BIF 5.1 register-address definition header. It starts with the file copyright/license and include guard, then defines a large set of preprocessor constants mapping BIF, PCI/PCIe configuration, indirect, wrapper, RFE, and per-device/function register names to numeric offsets.

The file is data-like C preprocessor content only. There are no functions, structs, enums, bitfield masks, or executable statements in this range. The requested range ends at `ixPSX80_BIF_LM_PCIETXMUX3`, inside the larger `ixPSX80_BIF_*` register family; the rest of that family and later PSX81/PIF/PHY definitions are outside this chunk.

## APIs And Data Defined

- Header guard: `BIF_5_1_D_H`.
- Direct MMIO/config-space aliases beginning with `mm*`, including:
  - `mmMM_INDEX`, `mmMM_INDEX_HI`, `mmMM_DATA`, and `mmBIF_MM_INDACCESS_CNTL` for indexed access plumbing.
  - Core BIF controls such as `mmBUS_CNTL`, `mmCONFIG_*`, `mmBIF_SCRATCH*`, reset controls, interrupt controls, debug registers, credit controls, doorbell controls, bus/devfunc lists, peer FB offsets, BACO controls, VDDGFX ranges, SMU index/data, and XDMA aperture registers.
  - HDP and GARLIC coherency/flush registers, including start/end flush ranges, request/done registers, and producer-pointer coherency aliases for CP, SDMA, UVD, SAM, and VCE clients.
  - BIOS scratch registers `mmBIOS_SCRATCH_0` through `mmBIOS_SCRATCH_15`.
  - PCI/PCIe configuration-space symbols such as vendor/device IDs, command/status, BARs, ROM base, MSI, PCIe capability, AER, VC, DPA, ACS, ATS, PASID, TPH, multicast, LTR, and lane equalization registers.
- Indirect aliases beginning with `ix*`, including:
  - `_IND` versions of many direct BIF/HDP/GARLIC/BIOS/RB registers at `0x109...` or `0x130...` style addresses.
  - `ixPCIE_*` and `ixPCIEP_*` PCIe core/link/transaction-layer register addresses.
  - `ixD2F1_*` through `ixD2F5_*` and `ixD3F1_*` through `ixD3F5_*` repeated per-device/function PCIe port and configuration register blocks.
  - Wrapper strap/link-training/efuse/latency-counter/debug-timer blocks for `ixPSX80_WRP_*` and `ixPSX81_WRP_*`.
  - RFE reset, powerdown, command-status, timeout, and IMP arbitration definitions under `ixRFE_*`.
  - The beginning of the `ixPSX80_BIF_*` register block: PCIe core, performance counters, straps, PRBS counters, software reset controls, CPM control, and link-manager TX mux registers.

These macros are the public API of this header: consumers include the file and pass the numeric constants to AMDGPU register read/write helpers or generated register access macros. The chunk defines register addresses only, not field masks or shifts.

## Control Flow

There is no runtime control flow in this chunk. The only preprocessing control flow is the include guard:

1. `#ifndef BIF_5_1_D_H` checks whether this header was already included.
2. `#define BIF_5_1_D_H` marks it included.
3. The macro table is emitted unconditionally until the matching `#endif`, which is outside the requested range.

Runtime control flow is supplied by external AMDGPU code that includes this header and uses these constants for MMIO, indexed register, PCIe configuration, reset, power-management, interrupt, debug, and link-training operations. The register names imply several operational flows, but the sequencing is not encoded here:

- Indexed access through `mmMM_INDEX`/`mmMM_DATA`, `mmNB_GBIF_INDEX`/`mmNB_GBIF_DATA`, `mmPCIE_INDEX`/`mmPCIE_DATA`, `mmC_PCIE_P_INDEX`/`mmC_PCIE_P_DATA`, and their wrapper-specific variants.
- Flush handshakes through `*_FLUSH_REQ` and `*_FLUSH_DONE` register pairs.
- Reset and powerdown command/status flows through `*_RESET_*`, `*_SOFTRST_*`, `*_PWDN_COMMAND`, and `*_PWDN_STATUS`.
- PCIe link and capability management through capability, link-control/status, equalization, AER, DPA, ACS/ATS/PASID, and per-port link controller symbols.

## State And Data Effects

- The chunk has no C storage and mutates no state by itself.
- Each macro is compile-time state: it binds a stable symbolic register name to a numeric address/offset expected by the BIF 5.1 hardware register map.
- Hardware-visible state is affected only when other code uses these constants in register accesses.
- Several symbol groups point at shared offsets because the same DWORD contains multiple logical fields. Examples visible in this chunk include `mmVENDOR_ID` and `mmDEVICE_ID` both at `0x0`, `mmCOMMAND` and `mmSTATUS` both at `0x1`, capability control/status pairs sharing offsets, and paired lane-equalization symbols sharing DWORDs for two lanes.
- The per-function families encode address-space selection in high bits. For example, `ixD2F1_*` uses `0x2000000`-style config addresses, while `ixD3F5_*` uses `0xb000000`-style addresses. The repeated low offsets preserve the same per-port register layout across functions.
- The chunk includes both direct and indirect views of related registers, so consumers must choose the access path that matches the hardware block and register aperture.

## Dependencies

- This header depends only on the C preprocessor and has no included headers in this range.
- Practical consumers depend on AMDGPU register access infrastructure elsewhere in the driver, such as MMIO and indexed-register helpers/macros that know how to interpret `mm*` and `ix*` constants.
- It is paired with other generated ASIC register headers, especially field mask/shift headers for BIF 5.1. This `_d.h` file gives addresses; bit definitions are expected in sibling headers rather than in this chunk.
- The hardware contract is the AMD BIF 5.1 register map. Correctness depends on the constants matching the ASIC's MMIO, PCIe config, wrapper, RFE, and PSX register address spaces.
- Consumers that touch PCIe capabilities also depend on PCI/PCIe semantic definitions outside this header; this file only names the DWORD offsets used by this AMD register access layer.

## Risks And Invariants

- Address integrity is the central invariant. A single incorrect literal can direct register access to the wrong hardware register, which may corrupt configuration, hang a bus transaction, break power management, or produce misleading debug/performance data.
- Many duplicate offsets are intentional because one register DWORD exposes multiple logical names. Automated duplicate-detection or deduplication should not collapse them without checking PCI/PCIe layout semantics.
- The `mm*` and `ix*` prefixes are meaningful access-path hints. Replacing one family with the other can change how the address is routed.
- The generated/repetitive per-function blocks must remain positionally and numerically consistent. `D2F1` through `D3F5` share register names and low offsets while differing in high address selector bits.
- The chunk ends mid-family after `ixPSX80_BIF_LM_PCIETXMUX3`. Any analysis or transformation that assumes the `ixPSX80_BIF_*` block is complete at line 2976 would miss continuation definitions in the next chunk.
- There are no bit masks here, so callers must not infer field positions from names alone. The matching mask/shift definitions are required for safe read-modify-write operations.
- These definitions are likely generated from hardware register data. Manual edits are high risk unless the generator and downstream validation tests are known.

## Unresolved Cross-Chunk References

- The include guard close and the remainder of `bif_5_1_d.h` are after this chunk.
- The `ixPSX80_BIF_*` block continues beyond line 2976, starting with additional link-manager and later PSX/PIF/PHY definitions.
- Sibling field-definition headers that define masks/shifts for these addresses are outside this chunk.
- Driver code that consumes these constants for register reads/writes, reset sequencing, PCIe link management, BACO/power gating, flush handshakes, doorbell setup, and debug/performance collection is outside this source range.
- The hardware generation process or authoritative register database used to create this header is not visible here.


### chunk_cae5cd1f26aa_0002 lines 2977-3577

# Chunk Research: chunk_cae5cd1f26aa_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_d.h`
Line range: 2977-3577

## Scope

This chunk covers the final visible tail of the `PSX80_BIF_LM_*` register-address block, a full `PSX81_BIF_PCIE` register-address block, both `PSX80_PHY0` and `PSX81_PHY0` PCIe PHY register-address blocks, both `PSX80_PIF0` and `PSX81_PIF0` blocks, and the closing `#endif` for the `BIF_5_1_D_H` include guard.

The file is generated-style register documentation for AMD BIF 5.1 hardware. It contains only preprocessor `#define` constants mapping symbolic register names to numeric MMIO/indirect-register addresses. There are no functions, structs, enum declarations, inline helpers, or executable statements in this range.

## APIs And Constants Defined In This Chunk

### Tail of `PSX80_BIF_LM`

Lines 2977-2987 finish a `PSX80_BIF_LM_*` link-management block that begins before this chunk. The visible constants cover RX lane mux registers `PCIERXMUX0` through `PCIERXMUX3`, lane enable, PRBS control, and power-control registers `POWERCONTROL` through `POWERCONTROL4`.

These addresses use the `0x1400125` through `0x140012f` range and are the `PSX80` counterparts to the `PSX81_BIF_LM_*` definitions later in this chunk.

### `PSX81_BIF_PCIE`

Lines 2988-3107 define the `PSX81_BIF_*` and `PSX81_BIF_PCIE_*` register names in the `0x1410000` through `0x141012f` address range.

Major groups:

- General PCIe control/debug/status: `RESERVED`, `SCRATCH`, `HW_DEBUG`, `CNTL`, `CONFIG_CNTL`, `DEBUG_CNTL`, `CNTL2`, `RX_CNTL2`, `TX_F0_ATTR_CNTL`, `CI_CNTL`, and `BUS_CNTL`.
- Link-controller state and status: `LC_STATE6` through `LC_STATE11`, plus `LC_STATUS1`, `LC_STATUS2`, and `LC_PM_CNTL`.
- Last-TLP capture and I2C access: `RX_LAST_TLP0-3`, `TX_LAST_TLP0-3`, `I2C_REG_ADDR_EXPAND`, `I2C_REG_DATA`, and `CFG_CNTL`.
- Packet/parser status: `P_CNTL`, `P_BUF_STATUS`, `P_DECODER_STATUS`, `P_MISC_STATUS`, and `P_RCV_L0S_FTS_DET`.
- Performance counters: global count control, TXCLK counters, master/slave request/completion counters, event port selectors, and a second TXCLK counter set.
- Strap and PRBS test registers: `STRAP_F0`, `STRAP_MISC`, `STRAP_MISC2`, `STRAP_PI`, `STRAP_I2C_BD`, `PRBS_CLR`, `PRBS_STATUS1/2`, `PRBS_FREERUN`, `PRBS_MISC`, `PRBS_USER_PATTERN`, bit counters, and `PRBS_ERRCNT_0` through `PRBS_ERRCNT_15`.
- Software reset and link-management controls: `SWRST_COMMAND_STATUS`, `SWRST_GENERAL_CONTROL`, command/control words `0-6`, `CPM_CONTROL`, `LM_CONTROL`, TX/RX mux registers, `LM_LANEENABLE`, `LM_PRBSCONTROL`, and `LM_POWERCONTROL*`.

This block mirrors the preceding `PSX80_BIF_PCIE` address layout outside the chunk, shifted from the `0x140....` base to the `0x141....` base.

### `PSX80_PHY0`

Lines 3108-3312 define `PSX80_PHY0` register addresses.

The common PHY block at lines 3108-3128 covers fuse words, electrical-idle/common DFX controls, deemphasis selection, lane power management, adaptation controls, adaptation bypass/debug values, lane control, TX/RX test debug, and CDR phase/frequency controls. These use the `0x12062xx` address range.

The RX lane block at lines 3129-3227 follows a repeated broadcast-plus-lane pattern. For each register family, the `BROADCAST` alias uses a `0x120fe..` address, while per-lane aliases use lane bases `0x1200000`, `0x1200100`, ... `0x1200700` with a small register offset. Families defined here are:

- `RX_CMD_BUS_RX_CONTROL`
- `RX_CMD_BUS_GLOBAL_FOR_RX`
- `RX_RX_CTL`
- `RX_DLL_CTL`
- `RX_RXTEST_REGS`
- `RX_ELECIDLE_DEBUG`
- `RX_ADAPTCTL`
- `RX_FOMCALCCTL`
- `RX_ADAPT_CFG_BYP_EN`
- `RX_DBG_BYP_EN`
- `RX_ADAPTDBG1`

The TX lane block at lines 3228-3290 uses the analogous broadcast-plus-lane pattern, with broadcast addresses under `0x120ff..` and per-lane addresses under `0x1202000`, `0x1202100`, ... `0x1202700`. Families defined here are:

- `TX_CMD_BUS_TX_CONTROL`
- `TX_DFX`
- `TX_DEEMPH`
- `TX_TSTMARGDEEMPH`
- `TX_MARGDEEMPHSTATUS`
- `TX_TXCNTRL`
- `TX_CMD_BUS_GLOBAL_FOR_TX`

The PLL block at lines 3291-3312 defines HTPLL/ROPLL and LCPLL addresses. HTPLL/ROPLL registers include power-down, control, test debug, frequency mode, update control, and fuse process registers. LCPLL registers include power-down, control, test debug, frequency mode, LC VCO control, and update control registers.

### `PSX81_PHY0`

Lines 3313-3517 repeat the same `PHY0` common/RX/TX/PLL families for `PSX81`.

The address layout is parallel to `PSX80_PHY0`, but with base values shifted from `0x120....` to `0x121....`:

- Common PHY addresses use `0x12162xx`.
- RX broadcast addresses use `0x121fe..`; RX lane addresses use `0x1210000` through `0x1210700` base steps.
- TX broadcast addresses use `0x121ff..`; TX lane addresses use `0x1212000` through `0x1212700` base steps.
- HTPLL/ROPLL and LCPLL addresses use `0x12141xx` and `0x12140xx`.

The visible families and naming pattern match the `PSX80_PHY0` block, which matters for code or scripts that derive lane-specific register names mechanically from prefix, lane, and offset.

### `PSX80_PIF0` and `PSX81_PIF0`

Lines 3518-3546 define `PSX80_PIF0_*` addresses under the `0x1100001` through `0x1100023` range. Lines 3547-3575 define the equivalent `PSX81_PIF0_*` addresses under `0x1110001` through `0x1110023`.

Each PIF block contains scratch/debug/strap/control registers, TX/RX controls, global overrides, BIF command status, command-bus control/global override, and paired per-lane override registers for lanes 0 through 7.

### Include Guard Close

Line 3577 closes the `BIF_5_1_D_H` include guard that opened near the beginning of the file. This chunk therefore contains the end of the public macro surface for the header.

## Control Flow

There is no runtime control flow in this chunk. The only processing flow is C preprocessor inclusion:

1. A consumer includes `bif/bif_5_1_d.h`.
2. If `BIF_5_1_D_H` is not already defined, all macros in this header become visible.
3. The constants in this chunk can then be used as register identifiers in MMIO or indirect-register access paths elsewhere in the AMDGPU driver.
4. Line 3577 closes the include guard.

The lane-register naming pattern creates an implicit selection model for callers: use a `BROADCAST` macro to address all lanes in a PHY sub-block, or use a `LANE0` through `LANE7` macro to address an individual lane. That selection behavior is not implemented here; it is encoded by address constants and consumed by lower-level register access code outside this header.

## State And Data Model

This chunk does not define mutable program state. Its state model is hardware-facing:

- `PSX80` and `PSX81` identify two parallel PCIe/BIF instances or address spaces.
- `BIF_PCIE` constants address PCIe controller, link state, performance, PRBS, reset, and link-management registers.
- `PHY0_COM_COMMON` constants address common PHY configuration and debug state.
- `PHY0_RX_*` and `PHY0_TX_*` constants address lane-local or broadcast RX/TX PHY state.
- `HTPLL_ROPLL` and `LCPLL_LCPLL` constants address clock-generation and PLL state.
- `PIF0` constants address PIF control, global override, command-bus, and per-lane override state.

The register values behind these addresses are hardware state, not C variables. Correct interpretation of individual bits depends on companion mask/shift headers or hardware documentation outside this chunk.

## Dependencies

Direct dependencies visible in the chunk are minimal:

- The chunk depends on the `BIF_5_1_D_H` include guard opened earlier in the same file.
- It depends on the broader generated naming convention used by AMD ASIC register headers: `ix`-prefixed identifiers denote indirect/indexed register addresses, while `mm`-prefixed identifiers earlier in the file denote MMIO register offsets.
- Bitfield semantics are not present here. Consumers generally need corresponding mask/shift definitions, likely in a sibling `*_sh_mask.h` header, or external hardware documentation.

Repository search found direct includes of this header in AMDGPU sources such as `uvd_v6_0.c`, `iceland_ih.c`, `tonga_ih.c`, and `cz_ih.c`. Sample symbols from this chunk, such as `ixPSX81_BIF_PCIE_CNTL`, `ixPSX81_PHY0_RX_ADAPTCTL_*`, `ixPSX80_PHY0_TX_DEEMPH_*`, and `ixPSX81_PIF0_CTRL`, were not found as direct textual uses outside this header in the searched AMDGPU C/H files, so these definitions may be present for completeness, indirect access tables, generated consumers, or hardware documentation parity rather than current direct call-site use.

## Risks And Invariants

- Address accuracy is critical. A one-digit error can redirect a read or write to a different hardware register, potentially affecting reset, lane power, PLL, PRBS, or PIF override behavior.
- The repeated lane patterns are easy to corrupt mechanically. For RX lanes, the lane index is encoded by `0x100` increments from lane 0 through lane 7; TX lanes use the same stride from the TX base. Broadcast aliases use separate `fe` or `ff` address regions and must not be confused with lane 7.
- `PSX80` and `PSX81` blocks are structurally parallel but use different base address ranges. Copying a symbol name without matching the correct numeric base would silently target the wrong instance.
- The chunk starts in the middle of the `PSX80_BIF_LM_*` family. Any per-family analysis must include the previous chunk for the beginning of that block.
- The chunk ends the header. Adding definitions after line 3577 would place them outside the include guard unless the guard close is moved intentionally.
- Because these are macros, there is no type safety. Consumers can pass any constant to the wrong register access path unless higher-level code enforces address-space discipline.

## Unresolved Cross-Chunk References

- Lines before 2977 contain the beginning of the `PSX80_BIF_LM_*` family and the full preceding `PSX80_BIF_PCIE` block. This chunk only sees the tail of `PSX80_BIF_LM`.
- The header prologue, license, include-guard open, and earlier `mm*`/`ix*` register groups are outside this chunk.
- Bit masks, shifts, reset values, and field-level semantics are absent from this chunk and must be resolved from sibling generated headers or hardware documentation.
- Runtime consumers of these specific `ixPSX80/ixPSX81` constants are not visible in this chunk. The include users are visible elsewhere, but exact register-access pathways require cross-file analysis.

