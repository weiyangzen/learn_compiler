# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_0_regs.h

## Purpose
This header is an auto-generated Gaudi ASIC register map for the `NIF_RTR_CTRL_0` hardware block, identified in the file banner as prototype `RTR_CTRL`. Its role is to give driver code symbolic names for the memory-mapped register offsets belonging to router-control instance 0, replacing raw constants with stable preprocessor macros. The register set covers address permutation, HBM/SRAM scrambling polynomials, rate-limiter controls, end-to-end traffic controls and counters, non-linear address translation tables, range-based security/privacy filters, and RGL latency/token management.

## Important APIs and Data Structures
There are no C functions, structs, enums, or inline helpers in this header. The entire API surface is the macro namespace rooted at `mmNIF_RTR_CTRL_0_...`, with several meaningful register families:

- `mmNIF_RTR_CTRL_0_PERM_SEL` selects a permutation or routing mode for the block.
- `mmNIF_RTR_CTRL_0_HBM_POLY_H3_0` through `_27` and `mmNIF_RTR_CTRL_0_SRAM_POLY_H3_0` through `_14` define polynomial tables used for HBM and SRAM scrambling/hash behavior.
- `mmNIF_RTR_CTRL_0_SCRAM_*`, `mmNIF_RTR_CTRL_0_RL_*`, and related timeout/saturation/reset registers expose scrambler enables and rate-limiter control for HBM, PCI, and SRAM paths.
- `mmNIF_RTR_CTRL_0_E2E_*` registers control end-to-end path enablement, transfer sizes, programmable counter seeds/wraps, and per-HBM-channel counter values for AR and AW traffic.
- `mmNIF_RTR_CTRL_0_NON_LIN_EN`, `mmNIF_RTR_CTRL_0_NL_*` registers describe non-linear SRAM/HBM bank selection and offset tables, including HBM port-controller selection (`NL_HBM_PC_SEL_*`).
- `mmNIF_RTR_CTRL_0_RANGE_SEC_*` and `mmNIF_RTR_CTRL_0_RANGE_PRIV_*` provide 16-entry base/mask tables for secure and privileged access windows on both AW and AR directions, plus hit-status registers.
- `mmNIF_RTR_CTRL_0_RGL_*` registers provide configuration, shift, expected-latency, token, bank-ID, and watchdog state for what appears to be a regulator or request-governor sub-block.

The address span in this instance runs from `0x386108` (`PERM_SEL`) through `0x386CBC` (`NL_HBM_PC_SEL_3`).

## Control Flow
The header itself contains no executable control flow. The implied control flow for consumers is register-programming oriented:

1. Include the header to obtain symbolic MMIO addresses for `NIF_RTR_CTRL_0`.
2. Program configuration tables such as permutation selection, scrambling polynomials, non-linear address tables, and AW/AR security ranges before traffic is enabled.
3. Enable optional behaviors such as scrambling, end-to-end checking, or rate limiting through the relevant `*_EN` registers.
4. Observe runtime behavior through saturation, hit, watchdog, and counter registers such as `RL_*_SAT`, `RANGE_*_HIT_*`, `RGL_WDT`, and `E2E_*_CTR_CNT`.
5. Reset or retune subsystems using dedicated control registers like `RL_*_RST`, timeout values, counter wrap thresholds, or token/latency programming.

The ordering is inferred from naming only; the file does not define required initialization sequences or bitfields.

## Dependencies
This file depends only on the C preprocessor and normal kernel header inclusion mechanics:

- Include guard: `ASIC_REG_NIF_RTR_CTRL_0_REGS_H_`.
- Preprocessor `#define` constants for all exported symbols.
- Auto-generation contract stated in the banner: manual edits are expected to be overwritten.

No types or symbols from sibling headers are referenced directly. In practice, useful consumption requires external MMIO access helpers and bitfield knowledge, but those are not present in this file.

## Integration Points
The main integration point is any Gaudi driver code that performs reads or writes against the `NIF_RTR_CTRL_0` register aperture. The naming pattern suggests a few integration expectations:

- MMIO helpers can use these macros as offsets or absolute addresses when configuring router-control instance 0.
- Code that manages HBM routing, SRAM access, PCI path throttling, or address translation can align its register writes with the families exposed here.
- Security or privilege enforcement code can populate the 16-entry AW/AR range tables using the `RANGE_SEC_*` and `RANGE_PRIV_*` groups.
- Telemetry or diagnostics code can sample the E2E counter groups, rate-limiter saturation flags, range-hit registers, and RGL watchdog state for runtime validation.
- Because the symbol set is instance-numbered, generic code can likely swap this header for peer instance headers when targeting `NIF_RTR_CTRL_1` through `_6`.

## Risks
- The file exposes only register addresses, not field definitions. Misprogramming remains easy unless paired with separate bitfield documentation.
- The header is auto-generated. Local edits are unsafe and can be lost during regeneration.
- Dense repeated tables such as the 16-entry AW/AR range windows and multi-channel E2E counters are prone to off-by-one indexing errors in consumers.
- Names imply security, privilege, scrambling, and rate-limiter behavior. Incorrect use could silently weaken access controls or destabilize traffic shaping.
- The addresses appear absolute and block-specific. Using the wrong instance header would program a different hardware aperture with no compile-time protection.

## Test and Build Signals
- Build signal: this header is lightweight and should compile anywhere the preprocessor can resolve the include; there are no type dependencies or function bodies.
- Build signal: the include guard and consistent macro namespace reduce collision risk, but including multiple instance headers together still requires consumers to choose the correct symbol prefix.
- Test signal: because the file contains no executable logic, meaningful validation is integration-level, such as checking that writes land in the expected `0x386108` to `0x386CBC` MMIO window and that runtime counters/hit registers respond.
- Test signal: E2E counter registers, range-hit registers, `RL_*_SAT`, and `RGL_WDT` provide visible hardware feedback that can be used to confirm driver programming during bring-up.
