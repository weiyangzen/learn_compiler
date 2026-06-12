# Research: sources/linux/drivers/clk/rockchip/softrst.c

## Purpose
This file implements the generic Rockchip software-reset controller. It converts a mapped reset register block and optional lookup table into a Linux `reset_controller_dev` that can assert and deassert individual reset lines.

## Important APIs/data structures
- `struct rockchip_softrst`: owns the `reset_controller_dev`, optional ID lookup table, register base, register geometry, flags, and spinlock.
- `rockchip_softrst_assert()` and `rockchip_softrst_deassert()`: reset-controller operations.
- `static const struct reset_control_ops rockchip_softrst_ops`: operation table registered with the reset framework.
- `rockchip_register_softrst_lut()`: exported constructor used by SoC-specific reset files.
- `ROCKCHIP_SOFTRST_HIWORD_MASK`: flag from `clk.h` selecting hiword-write semantics.

## Control flow
- SoC code calls `rockchip_register_softrst_lut()` with a DT node, optional lookup table, number of registers, base address, and flags.
- The function allocates `struct rockchip_softrst`, initializes register geometry, fills `reset_controller_dev`, and registers it with `reset_controller_register()`.
- On reset requests, `rockchip_softrst_assert()` or `_deassert()` optionally remap the logical reset ID through `lut`, then compute `bank` and `offset`.
- If hiword mode is enabled, the code writes a single hiword-update value directly; otherwise it performs a locked read-modify-write sequence.

## Dependencies
- Linux reset-controller framework, IO accessors, spinlocks, and memory allocation.
- SoC-specific lookup tables provided by files such as `rst-rk3506.c`, `rst-rk3588.c`, and `rst-rv1126b.c`.

## Integration points
- Acts as the common runtime backend for all Rockchip `*_rst_init()` helpers declared in `clk.h`.
- Uses the DT node passed from the CRU driver so reset consumers can resolve the controller by OF phandle.

## Risks
- Lookup-table encoding and `num_per_reg` interpretation must match exactly; otherwise the controller toggles the wrong bit.
- Non-hiword mode uses read-modify-write and therefore relies on the local spinlock for correctness under concurrency.
- The registration path leaks no cleanup handle; once registered, teardown is not modeled here.

## Test/build signals
- Build signal is successful compilation with `CONFIG_RESET_CONTROLLER`.
- Runtime signals include successful `reset_controller_register()` and correct assert/deassert behavior for consumers.
- Failure paths log a registration error with `pr_err()` when controller registration fails.
