# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_1_regs.h

## Purpose
This header is the auto-generated register definition file for the `NIF_RTR_CTRL_1` Gaudi router-control block. It provides symbolic names for the second instance of the `RTR_CTRL` register map so driver code can target the instance-1 MMIO aperture without embedding raw addresses. The content mirrors the capabilities of controller 0 while relocating them into the `0x396xxx` range for this instance.

## Important APIs and Data Structures
The file exports only preprocessor macros and no callable APIs or typed data structures. The substantive interface is the `mmNIF_RTR_CTRL_1_*` symbol family:

- `PERM_SEL` for instance-level permutation or policy selection.
- `HBM_POLY_H3_*` and `SRAM_POLY_H3_*` tables for HBM and SRAM scrambling/hash polynomial programming.
- `SCRAM_SRAM_EN`, `SCRAM_HBM_EN`, and `RL_*` controls for scrambler and rate-limiter behavior on HBM, PCI, and SRAM paths.
- `E2E_*` registers for end-to-end enablement, read/write size control, programmable counters, and detailed per-channel AR/AW accounting.
- `NON_LIN_EN`, `NL_SRAM_BANK_*`, `NL_SRAM_OFFSET_*`, `NL_HBM_OFFSET_*`, `NL_HBM_SEL_*`, and `NL_HBM_PC_SEL_*` for non-linear address remapping.
- `RANGE_SEC_*` and `RANGE_PRIV_*` tables for 16 secure and privileged windows in both AW and AR directions, plus hit registers.
- `RGL_CFG`, `RGL_SHIFT`, `RGL_EXPECTED_LAT_*`, `RGL_TOKEN_*`, `RGL_BANK_ID_*`, and `RGL_WDT` for latency/token governance.

The instance-specific address coverage runs from `0x396108` through `0x396CBC`.

## Control Flow
There is no executable control flow in the header. Its intended use in control flow terms is as an address catalog for code that:

1. Includes the header when operating on router-control instance 1.
2. Programs base configuration tables for scrambling, remapping, and access windows.
3. Enables or resets runtime mechanisms through `*_EN` and `*_RST` registers.
4. Tunes watchdog, timeout, token, and counter-wrap behavior.
5. Samples counters and hit-status registers during diagnostics or steady-state monitoring.

The header does not define sequencing constraints, synchronization rules, or bit encodings, so consumers must supply those from separate logic or hardware documentation.

## Dependencies
- Include guard `ASIC_REG_NIF_RTR_CTRL_1_REGS_H_`.
- Plain `#define` macro expansion with no dependence on kernel types.
- Auto-generated source workflow, as indicated by the banner.

The file has no textual dependency on sibling headers, but it is operationally dependent on external code that knows how to access MMIO registers and interpret individual bits.

## Integration Points
- Gaudi driver paths that configure router-control instance 1 can use this header as the authoritative register namespace.
- Shared initialization code can reuse the same register-family logic used for other `NIF_RTR_CTRL_*` instances by switching to the `_1` prefix.
- Security and privilege setup code can populate the AW/AR range tables for this controller using the exposed 16-entry base/mask arrays.
- Runtime diagnostics can inspect per-channel E2E counters, saturation flags, range-hit registers, and watchdog state.
- Any generic per-instance loop over router controllers needs to bind instance 1 to this exact address window rather than the neighboring `_0` or `_2` windows.

## Risks
- The heavy repetition of indexed registers makes accidental copy/paste or wrong-index bugs likely in consumers.
- No bitfield definitions are included, so the macros alone do not make the programming model self-describing.
- Security/privacy range tables and traffic-governor registers can have large behavioral impact if misconfigured.
- Because the symbol set is almost identical to adjacent instance headers, using the wrong header may compile cleanly while targeting the wrong hardware block.
- Manual edits are unsafe because regeneration will overwrite the file.

## Test and Build Signals
- Build signal: the file is structurally simple and should never introduce code-generation or linkage issues by itself.
- Build signal: the stable prefix `mmNIF_RTR_CTRL_1_` gives compile-time name separation from the other instances.
- Test signal: integration tests can confirm correct targeting by checking activity in the `0x396108` to `0x396CBC` region and observing changes in counters or hit registers.
- Test signal: the presence of monitor-oriented registers such as `RANGE_SEC_HIT_*`, `RANGE_PRIV_HIT_*`, `RL_*_SAT`, and `RGL_WDT` suggests hardware-visible observability for validation.
