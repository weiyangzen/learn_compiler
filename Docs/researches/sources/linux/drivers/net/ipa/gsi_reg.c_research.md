# Research: sources/linux/drivers/net/ipa/gsi_reg.c

## Purpose

This file implements GSI register-map selection and register-space mapping. It validates whether a register id is available for the current IPA/GSI version, returns register descriptors for callers, maps the `"gsi"` MMIO resource at init, and unmaps it at exit.

## Important APIs/Data Structures

- `gsi_reg_id_valid()` encodes version availability for register ids, including inter-EE interrupt registers, `HW_PARAM_2`, and v5-only `HW_PARAM_4`.
- `const struct reg *gsi_reg(struct gsi *gsi, enum gsi_reg_id reg_id)` validates a register id and returns the descriptor from `gsi->regs`.
- `gsi_regs()` maps IPA versions to static register tables: v3.1, v3.5.1, v4.0, v4.5, v4.9, v4.11, and v5.0-family.
- `gsi_reg_init()` retrieves and maps the platform `"gsi"` memory resource and sets `gsi->regs`/`gsi->virt`.
- `gsi_reg_exit()` unmaps MMIO and clears the register pointers.

## Control Flow

`gsi_init()` calls `gsi_reg_init()` before channel initialization. `gsi_reg_init()` locates the `"gsi"` resource, verifies its start and size fit in a 32-bit addressable range expected by GSI register programming, selects the versioned register table, and calls `ioremap()`. Runtime register accesses call `gsi_reg()`, which warns on invalid register ids before returning descriptors. Exit calls `gsi_reg_exit()` to release the mapping.

## Dependencies

The file depends on Linux I/O mapping and platform resource APIs, `gsi.h` for the version stored in `struct gsi`, `gsi_reg.h` for register ids and external register-table declarations, and `reg.h` for generic register descriptor lookup. The actual register table definitions live outside this file.

## Integration Points

`gsi.c` uses `gsi_reg()` for nearly every hardware access. Platform device resources must provide a named `"gsi"` MMIO range. IPA version selection from platform data determines which register table this file installs, so data files and register descriptions must agree.

## Risks

Wrong version-to-register-table mapping can misprogram field offsets or unavailable registers. `gsi_reg()` returns `NULL` after a warning on invalid ids; callers generally assume valid descriptors, so invalid use can cascade into faults. The resource-range check is conservative around 32-bit offsets; changing address assumptions requires auditing register doorbell address calculations as well.

## Test/Build Signals

Build signals include linkage against all declared `gsi_regs_v*` tables. Probe-time signals include successful lookup of the `"gsi"` resource, no unsupported-version error, successful `ioremap()`, and no invalid-register warnings during setup. Runtime signals include correct channel/event count reads from `HW_PARAM_2` or `HW_PARAM_4` and stable interrupt/register behavior.
