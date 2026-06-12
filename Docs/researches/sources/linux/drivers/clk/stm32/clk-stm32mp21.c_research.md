# Research: sources/linux/drivers/clk/stm32/clk-stm32mp21.c

## Purpose
This file defines the STM32MP21 RCC clock and reset provider using the shared STM32 clock core. Its distinguishing feature is security-aware registration against RCC access-control registers and firewall-managed RIF resources, alongside large static descriptions for MP21 gate, mux, composite clock, and reset lines.

## Important APIs/data structures
- Parent arrays such as `adc1_src[]`, `usb2phy1_src[]`, and `mco*_src[]` expressed as `struct clk_parent_data` indexes into the internal clock namespace.
- `stm32mp21_muxes[]` and `stm32mp21_gates[]`: register-field descriptions used by the generic ops.
- Extensive static `clk_stm32_gate` and `clk_stm32_composite` objects representing interconnect bus clocks and kernel clocks.
- `stm32_rcc_get_access(void __iomem *base, u32 index)`: checks RCC security, CID filtering, and semaphore ownership in RCC access-control registers.
- `stm32mp21_check_security(...)`: resolves a clock’s `sec_id` either through the generic RCC access check or through the STM32 firewall API when the `SEC_RIFSC_FLAG` bit is set.
- `stm32mp21_clock_cfg[]`: ordered registration manifest built with `STM32_GATE_CFG` and `STM32_COMPOSITE_CFG`.
- `stm32mp21_reset_cfg[]`: explicit reset-line table built from `RESET_MP21`.
- `stm32mp21_clock_data`, `stm32mp21_reset_data`, and `stm32mp21_data`: SoC descriptor passed into `stm32_rcc_init`.

## Control flow
Probe maps the RCC block and immediately delegates to `stm32_rcc_init`. The generic init first registers resets from `stm32mp21_reset_data`, then iterates `stm32mp21_clock_cfg[]`.

For every candidate clock, the generic core may call `stm32mp21_check_security`. If `sec_id == SECF_NONE`, registration proceeds. Otherwise the handler inspects the encoded id. Plain ids go through `stm32_rcc_get_access`, which rejects secure bits, disabled CID permissions, or semaphore ownership by another compartment. Ids tagged with `SEC_RIFSC_FLAG` go through `stm32_firewall_get_firewall` and `stm32_firewall_grant_access_by_id`, reflecting peripherals whose access is mediated by the RIF firewall instead of direct RCC CID registers. A nonzero return causes that clock to be skipped.

Runtime clock behavior is mostly generic: gates are reference-counted, composites manage mux/divider/gate triplets, and reset operations are served by the shared reset driver using the explicit `stm32mp21_reset_cfg[]` table. The file’s static object set separates bus/interconnect clocks (`ck_icn_*`) from kernel/peripheral clocks (`ck_ker_*`), which helps consumers express both fabric and functional dependencies.

## Dependencies
- `clk-stm32-core.h` / generic clock core and `reset-stm32.h`.
- MP21 register definitions from `stm32mp21_rcc.h`.
- DT bindings from `<dt-bindings/clock/st,stm32mp21-rcc.h>` and `<dt-bindings/reset/st,stm32mp21-rcc.h>`.
- STM32 firewall interfaces from `<linux/bus/stm32_firewall_device.h>`.
- Linux MMIO, platform, and Common Clock Framework infrastructure.

## Integration points
- Direct consumer of `stm32_rcc_init`, which exposes both the clock provider and reset controller.
- Security path integrates both RCC-local access control registers and the external firewall framework.
- DT binding ids for clocks and resets are mirrored in `stm32mp21_clock_cfg[]` and `stm32mp21_reset_cfg[]`, making this file the concrete implementation of the binding contract.

## Risks
- Security checks can fail for policy rather than programming reasons; skipped clocks may look like missing driver support to consumers.
- The file mixes two access-control mechanisms (`stm32_rcc_get_access` and firewall grants); incorrect `sec_id` encoding would silently route a clock through the wrong path.
- Reset coverage is hand-authored. Any mismatch between binding id, register offset, and set/clear semantics would not surface until a specific reset consumer toggles that line.
- The access check assumes CID1 is the valid caller identity; changes in compartment assignment would require driver updates.

## Test/build signals
- Kernel builds will catch many issues because the file references generated register macros and binding constants extensively.
- Successful probe on MP21 validates MMIO mapping and at least the baseline security/reconciliation flow for the clocks that register.
- Runtime signals include peripheral clock requests and reset assertions by downstream drivers; security-restricted clocks need platform configurations that exercise both allowed and denied cases to get meaningful coverage.
