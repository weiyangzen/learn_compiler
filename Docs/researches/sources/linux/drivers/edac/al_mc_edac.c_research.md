# Research: sources/linux/drivers/edac/al_mc_edac.c

## Purpose

This file implements the EDAC memory-controller driver for Amazon Annapurna Labs memory controllers. It reads controller MMIO ECC registers, reports correctable and uncorrectable DRAM errors through the EDAC memory-controller framework, and supports either interrupt-driven reporting or polling fallback.

## Important APIs/Data Structures

- `struct al_mc_edac`: per-controller private state containing MMIO base, spinlock, and CE/UE IRQ numbers.
- Register layout macros define the hardware contract for status, counts, address fields, and syndrome fields.
- Core helpers:
- `prepare_msg()` formats a detailed rank/row/bank/column/syndrome message.
- `handle_ce()` and `handle_ue()` read counters/details, clear sticky bits, and report to EDAC.
- EDAC APIs:
- `edac_mc_alloc()`
- `edac_mc_add_mc()`
- `edac_mc_handle_error()`
- `edac_mc_del_mc()`
- Device-managed cleanup via `devm_add_action_or_reset()`.

## Control Flow

- `al_mc_edac_probe()` maps the MMIO resource, allocates a one-layer `mem_ctl_info`, stores `struct al_mc_edac` in `mci->pvt_info`, and discovers IRQs named `ue` and `ce` from the OF node.
- If either IRQ is missing, the driver switches to polling mode by setting `edac_op_state = EDAC_OPSTATE_POLL` and installing `al_mc_edac_check()`.
- If both IRQs are present, it uses interrupt mode with per-error-type handlers.
- `handle_ce()` / `handle_ue()`:
- read the error count register,
- bail out if the relevant count is zero,
- read address and syndrome registers,
- clear the associated count and sticky error bits,
- decode rank/row/bank-group/bank/column via `FIELD_GET`,
- report via `edac_mc_handle_error()`.
- IRQ handlers simply call the relevant `handle_*()` routine and return `IRQ_HANDLED` only when an error was actually present.
- Remove is handled indirectly by devm cleanup plus EDAC core deregistration.

## Dependencies

- Compile-time: `ARCH_ALPINE || COMPILE_TEST`, EDAC core, OF IRQ helpers, platform device support.
- Runtime:
- MMIO resource 0 must exist.
- Optional named interrupts `ue` and `ce` improve behavior but are not required.
- Uses EDAC memory-controller framework and standard Linux MMIO helpers.

## Integration Points

- Matches `amazon,al-mc-edac` through OF.
- Shares the global EDAC `edac_op_state` policy knob with other drivers.
- Exposes DIMM capability to EDAC as DDR3/DDR4 with SECDED support, but models the topology as a single chip-select layer with one DIMM entry.

## Risks

- The driver mutates global `edac_op_state` based on local probe results; mixed-driver systems may find that surprising.
- Partial IRQ availability creates a hybrid mode where one error class is interrupt-driven and the other is polled. That is practical, but harder to reason about.
- The reported location is detailed in the message string, but `edac_mc_handle_error()` is called with page/channel metadata mostly left as zero or `-1`.
- Topology modeling is intentionally coarse, so EDAC userspace cannot infer rich DIMM layout from this driver.

## Test/Build Signals

- Built when `CONFIG_EDAC_AL_MC` is enabled.
- `MODULE_DEVICE_TABLE(of, ...)` and `module_platform_driver()` show standard platform-driver integration.
- The file contains no built-in test harness, but it has clear signal points for bring-up:
- IRQ presence drives interrupt versus polling mode.
- `dev_dbg()` traces expose raw ECC address registers.
