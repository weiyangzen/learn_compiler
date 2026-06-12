# Research: sources/linux/drivers/bus/qcom-ssc-block-bus.c

## Purpose

This file is a Qualcomm SSC block bring-up bus driver for SoCs where the subsystem cannot reliably initialize itself after power collapse. It sequences power domains, clocks, resets, clamp overrides, and AXI halt control so child devices in the SSC block can be accessed safely.

## Important APIs/Data Structures

- `struct qcom_ssc_block_bus_data` stores all state required for SSC bring-up: power-domain handles, MMIO override registers, halt regmap, multiple clocks, resets, and the AXI halt offset.
- `qcom_ssc_block_bus_init()` performs the ordered enable/deassert/unhalt sequence and contains the rollback ladder for failures.
- `qcom_ssc_block_bus_deinit()` reverses the initialization sequence during remove.
- `qcom_ssc_block_bus_pds_attach()`, `_detach()`, `_enable()`, and `_disable()` manage the named generic power domains `ssc_cx` and `ssc_mx`.
- `qcom_ssc_block_bus_probe()` acquires every dependency from DT/resources, enables the power domains, runs initialization, and populates child devices.

## Control Flow

- Probe allocates private data, maps two named override registers (`mpm_sscaon_config0` and `...config1`), acquires two resets, resolves six clocks, parses the `qcom,halt-regs` phandle to a syscon regmap plus offset, and attaches to the required power domains.
- It then raises power-domain performance states and runtime PM votes through `qcom_ssc_block_bus_pds_enable()`.
- `qcom_ssc_block_bus_init()` enables clocks in a strict order, clears clamp/ack override bits, enables the north aggregation clock, deasserts `ssc_reset` then `ssc_bcr`, writes `0` to `AXI_HALTREQ_REG` to unhalt the bus, and finally enables SSC-local clocks.
- On any failure within init, the function walks back the sequence: disable clocks, reassert resets, re-halt AXI, and restore the override bits.
- Successful probe populates child devices with `of_platform_populate()`. Remove deinitializes the block, drops power-domain votes, detaches domains, and disables runtime-PM/PM-clock state.

## Dependencies

- Clock and reset frameworks for a relatively large dependency set.
- Generic power-domain attach and runtime PM voting APIs.
- Syscon/regmap access for the halt register block.
- OF child population and phandle parsing.

## Integration Points

- This driver is a prerequisite bus node for SSC-resident child devices; without its sequencing, children may probe against inaccessible hardware.
- Platform firmware/DT provides all policy inputs: override-register resources, reset names, clock names, power-domain names, and halt regmap linkage.
- The AXI halt syscon ties this bus driver to a separate register provider rather than a locally mapped resource.

## Risks

- Bring-up is highly order-sensitive; changing reset, clock, or halt sequencing can leave the SSC block partially alive but still unreachable.
- Probe does not check the return value of `qcom_ssc_block_bus_init()`, so an initialization failure after power domains are enabled could still fall through to child population. That is a substantive robustness risk in this file.
- The remove path disables PM helpers (`pm_runtime_disable()` and `pm_clk_destroy()`) even though probe never enabled corresponding runtime-PM or PM-clock ownership in this file, which suggests cleanup asymmetry.
- Power-domain voting uses `pm_runtime_get_sync()` on attached devices; partial failure relies on careful unroll to avoid stuck performance-state votes.

## Test/Build Signals

- Build signal: standard `module_platform_driver(qcom_ssc_block_bus_driver)` registration.
- Runtime signal: successful probe should attach and enable both SSC power domains, complete the init sequence, and populate child devices.
- Failure signal: dependency acquisition errors are reported with `dev_err_probe()`, while deeper init failures would currently be underreported because probe ignores the init return code.
- Removal signal: SSC clocks should be disabled, resets reasserted, and power-domain votes released.
