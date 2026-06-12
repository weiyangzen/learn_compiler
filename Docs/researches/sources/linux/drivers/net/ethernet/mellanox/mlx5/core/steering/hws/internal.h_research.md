# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/internal.h

## Purpose
`internal.h` is the central private include for the mlx5 HWS implementation. It gathers Linux/mlx5 dependencies and local HWS subsystem headers, defines shared sizing/logging macros, and provides small utility helpers used throughout the HWS code.

## Important APIs/Data Structures
- Includes local modules for PRM layouts, public HWS API, pools, vports, context, table, send queue, action STE pool, rules, commands, actions, definers, matchers, debug, pattern/argument handling, and BWC.
- Defines byte/word sizing constants (`W_SIZE`, `DW_SIZE`, `BITS_IN_BYTE`, `BITS_IN_DW`) and `MLX5HWS_TABLE_TYPE_BASE`.
- Defines logging wrappers `mlx5hws_err`, `mlx5hws_info`, and `mlx5hws_dbg`.
- Provides `is_mem_zero()` and a local `align()` helper.

## Control Flow
There is no module-level control flow. Inline helpers are simple: `is_mem_zero()` warns on zero-size input and otherwise compares all bytes to the first byte after confirming the first byte is zero; `align()` rounds a value up to an alignment mask.

## Dependencies
It depends on Linux mlx5 transport/vport headers, flow steering core, workqueue helpers, and the entire local HWS include graph. Because many `.c` files include this header, it effectively controls the private compilation environment for HWS.

## Integration Points
`matcher.c`, `rule.c`, `pool.c`, `pat_arg.c`, and other HWS implementation files include `internal.h` for shared declarations and logging. It is intentionally not a public API boundary; `mlx5hws.h` provides the external interface.

## Risks
As an umbrella header, it can hide include-order and dependency cycles. The local `align()` name may conflict conceptually with common kernel alignment helpers, so users must understand it is a simple power-of-two mask operation. `is_mem_zero()` treats zero-size as true after warning, which can mask invalid caller state if warnings are ignored.

## Test/Build Signals
Any HWS build exercises this header. Useful signals are warning-free compilation of all HWS implementation files and runtime logs that include the correct mlx5 core device context through the logging macros.
