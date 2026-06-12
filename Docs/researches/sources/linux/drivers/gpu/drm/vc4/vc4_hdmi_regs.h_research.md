# Research: sources/linux/drivers/gpu/drm/vc4/vc4_hdmi_regs.h

## Purpose

This header defines the HDMI register abstraction used by the vc4 HDMI driver. It assigns symbolic register fields to generation-specific register banks and offsets, provides register tables for VC4, VC5 HDMI0/HDMI1, and VC6 HDMI0/HDMI1 variants, maps register banks to `struct vc4_hdmi` I/O bases, and implements guarded inline read/write helpers.

## Important APIs/Data Structures

- `enum vc4_hdmi_regs` identifies register banks: invalid, VC4 HDMI core, VC4 HD block, and VC5-style CEC, CSC, DVP, PHY, packet RAM, and rate-manager banks.
- `enum vc4_hdmi_field` is the logical register namespace used by HDMI code. It covers CEC, clocks, CSC, CTS/N/MAI audio, packet RAM, scheduler, hotplug, timing, PHY, scrambler, DVP, format-detect, and related fields.
- `struct vc4_hdmi_register` stores a logical register name, bank, and offset. Variant tables are arrays indexed by `enum vc4_hdmi_field`.
- `_VC4_REG()` and bank-specific macros such as `VC4_HD_REG()`, `VC4_HDMI_REG()`, `VC5_PHY_REG()`, and `VC5_RAM_REG()` build table entries.
- `vc4_hdmi_fields[]`, `vc5_hdmi_hdmi0_fields[]`, `vc5_hdmi_hdmi1_fields[]`, `vc6_hdmi_hdmi0_fields[]`, and `vc6_hdmi_hdmi1_fields[]` encode the different register layouts.
- `__vc4_hdmi_get_field_base()` maps a bank enum to the matching `struct vc4_hdmi` base pointer.
- `vc4_hdmi_read()` and `vc4_hdmi_write()` are the inline accessors used through `HDMI_READ()` and `HDMI_WRITE()` macros.

## Control Flow

- `vc4_hdmi.c` selects one of the register tables in each `struct vc4_hdmi_variant`. That table and its `num_registers` define which logical fields can be accessed on that hardware.
- Resource init maps the I/O bases into the `struct vc4_hdmi` fields that correspond to the banks used by the selected table.
- A read validates runtime PM state, fails KUnit tests that accidentally access real HDMI registers, checks the logical field index against `variant->num_registers`, resolves the field's bank base, warns on invalid or unknown mappings, and returns `readl(base + offset)`.
- A write additionally asserts that `hdmi->hw_lock` is held, performs the same runtime PM, KUnit, bounds, and base checks, then writes with `writel(base + offset)`.
- Debugfs regset construction in `vc4_hdmi.c` iterates the selected variant table and groups entries by register bank.

## Dependencies

- `linux/pm_runtime.h` is used to warn on register access while the HDMI device is runtime-suspended.
- `vc4_hdmi.h` supplies `struct vc4_hdmi`, variant table pointers, and register base members.
- Register field values and bit masks used after these accessors are mostly defined in `vc4_regs.h` and `vc4_hdmi.c`/`vc4_hdmi_phy.c`.
- KUnit integration is through `kunit_fail_current_test()`, guarding unit tests from touching hardware-backed accessors.

## Integration Points

- `vc4_hdmi.c` uses these accessors for reset, hotplug, CSC, timing, infoframes, scrambling, audio, CEC, runtime PM, and debugfs.
- `vc4_hdmi_phy.c` uses the same accessors for PHY, PLL, RM, and lane programming.
- Variant definitions in `vc4_hdmi.c` must pair the correct register table with the correct resource mapping callback.
- The register IDs are a cross-file ABI inside the driver: logical field numbers used in C code must be present at the expected index in every table for every variant that can reach that code path.

## Risks

- The tables are sparse by logical behavior but dense by enum index. Adding a new `enum vc4_hdmi_field` requires updating `num_registers` coverage and all variant tables that need the field.
- If a table entry uses the wrong bank or offset, all higher-level code still compiles but writes the wrong hardware register.
- `vc4_hdmi_write()` asserts `hw_lock`, but `vc4_hdmi_read()` does not. Read-modify-write sequences must still be protected by callers.
- Runtime PM warnings are not recovery. Register access while suspended can still be unsafe on real hardware.
- KUnit failure in the accessors means unit tests must use mock paths or avoid code paths that touch real HDMI registers.
- VC5 and VC6 share bank enum names such as `VC5_PHY` even when used by VC6 tables, so maintainers must not infer generation solely from the enum prefix.

## Test/Build Signals

- Build signal: every logical field referenced by `HDMI_READ()`/`HDMI_WRITE()` must exist in the selected variant table with `reg` and `offset` initialized.
- Probe signal: debugfs regsets should be populated with sensible counts for each mapped bank; missing bases produce warnings on access.
- Runtime signal: register debugfs files should show the expected bank groups for VC4 versus VC5/VC6 variants.
- Lockdep signal: write paths must hold `hw_lock`; lockdep assertions catch accidental unlocked writes.
- KUnit signal: tests that instantiate HDMI objects should avoid real register access because these helpers intentionally fail the current KUnit test.
