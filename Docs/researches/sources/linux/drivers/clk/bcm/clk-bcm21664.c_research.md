# Research: sources/linux/drivers/clk/bcm/clk-bcm21664.c

## Purpose
This file describes the Broadcom BCM21664 clock control units using the Kona clock framework. It is almost entirely declarative: the source encodes each CCU's clocks, gating, selectors, dividers, and policy registers, then hands those descriptors to the generic Kona setup helper.

## Important APIs/data structures
- `BCM21664_CCU_COMMON(...)`: macro wrapper around the shared Kona CCU descriptor machinery.
- `struct peri_clk_data` instances such as `frac_1m_data`, `hub_timer_data`, `sdio*_data`, `uartb*_data`, and `bsc*_data`.
- `struct ccu_data` instances `root_ccu_data`, `aon_ccu_data`, `master_ccu_data`, and `slave_ccu_data`.
- `kona_dt_*_ccu_setup()` callbacks and the matching `CLK_OF_DECLARE()` registrations.

## Control flow
There is no runtime probe function. During early DT scanning, each matching compatible invokes one of the `kona_dt_*_ccu_setup()` wrappers, which pass the corresponding static `ccu_data` block to `kona_dt_ccu_setup()`. The control flow is therefore: select compatible node, choose the correct CCU descriptor, and let the generic Kona layer instantiate the described clocks.

## Dependencies
- Shared Kona clock framework support from `clk-kona.h`.
- BCM21664 DT binding indices from `dt-bindings/clock/bcm21664.h`.
- Generic early clock-provider registration through `CLK_OF_DECLARE()`.

## Integration points
- Splits the BCM21664 clocking model into root, always-on, master, and slave CCUs, each with its own DT compatible.
- Relies on shared Kona helpers for the actual common-clock registration logic.
- Exports sleep and active variants of some clocks, such as the SDIO sleep clocks, to match the hardware CCU model.

## Risks
- The file is descriptor-heavy, so field-level mistakes in gate bits, trigger offsets, or selector widths will be hard to diagnose from the source alone.
- Comments marked `Verify` on the SDIO sleep clock parents indicate hardware uncertainty that may still require board-level validation.
- Policy-control fields are shared across many clocks, so a bad CCU-level description can affect an entire domain.

## Test/build signals
- Build signal: compilation proves the static descriptors remain compatible with the Kona helper macros and structures.
- Boot signal: each BCM21664 CCU compatible should register its clocks via the `CLK_OF_DECLARE()` callbacks.
- Functional signal: peripherals such as SDIO, UARTB, and BSC should resolve to the correct Kona-managed clocks and policy-controlled gating behavior.
