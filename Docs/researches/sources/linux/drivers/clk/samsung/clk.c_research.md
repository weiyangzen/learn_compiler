# Research: sources/linux/drivers/clk/samsung/clk.c

## Purpose
This file is the generic Samsung clock-provider utility layer. It allocates provider state, registers common fixed/mux/divider/gate clock types, handles alias publication, supports automatic clock-gating mode, and owns the shared suspend/resume register-cache mechanism.

## Important APIs/Data Structures
- `struct samsung_clk_provider` is allocated by `samsung_clk_init()` and carries the MMIO base, optional sysreg regmap, spinlock, auto-gating settings, and onecell clock table.
- `samsung_clk_save()`, `samsung_clk_restore()`, and `samsung_clk_alloc_reg_dump()` implement generic register snapshot storage.
- Registration helpers `samsung_clk_register_fixed_rate()`, `samsung_clk_register_fixed_factor()`, `samsung_clk_register_mux()`, `samsung_clk_register_div()`, `samsung_clk_register_gate()`, and `samsung_clk_register_alias()` are the main service APIs used by SoC files.
- `samsung_cmu_register_clocks()` and `samsung_cmu_register_one()` provide a higher-level path driven by `struct samsung_cmu_info`.

## Control Flow
Most SoC drivers call `samsung_clk_init()` first, then a sequence of the registration helpers to populate `ctx->clk_data.hws`. `samsung_clk_of_add_provider()` publishes that table to DT lookups, while `samsung_clk_add_lookup()` stores registered `clk_hw` pointers by ID.

For power management, `samsung_clk_extended_sleep_init()` pushes register-cache objects onto a global list and installs a syscore handler on first use. Suspend iterates the list, saves current registers, and optionally writes suspend-time overrides; resume restores the saved values. Auto-clock-gating support is layered through `samsung_register_auto_gate()`, `samsung_is_auto_capable()`, and `samsung_en_dyn_root_clk_gating()`.

## Dependencies
- Linux CCF, `clkdev`, MMIO, regmap, syscon, DT, and syscore infrastructure.
- Descriptor types and helper macros from local `clk.h`.

## Integration Points
- Every Samsung SoC clock description file in this subset calls into this utility layer.
- Auto-gating support reaches into a sysreg phandle via regmap, so it bridges CMU and sysreg state.
- The syscore suspend/resume path centralizes CMU register preservation for multiple Samsung clock domains.

## Risks
- The global register-cache list means suspend/resume behavior is shared across all Samsung CMUs; bad metadata in one CMU can affect global clock restoration.
- Auto-gating mode depends on exact resource sizing and sysreg wiring, with fallback to manual gates if DT is incomplete.
- Many helpers log and continue on per-clock registration failure, so partial trees can be published if callers do not validate completeness.

## Test/Build Signals
- Probe/build success is visible when SoC files can allocate providers and publish onecell tables without panics.
- Suspend/resume issues would show up as device regressions rather than direct test failures.
- Error logging exists for missing aliases, failed clock registration, failed provider addition, and unavailable sysreg nodes.
