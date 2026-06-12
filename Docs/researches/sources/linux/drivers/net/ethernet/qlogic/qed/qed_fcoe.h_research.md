# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_fcoe.h

## Purpose
`qed_fcoe.h` declares the internal QED FCoE support interface used by the shared device lifecycle. It defines the per-hwfn FCoE bookkeeping structure and provides real or stubbed FCoE lifecycle/statistics APIs depending on `CONFIG_QED_FCOE`.

## Important APIs/Data Structures
- `struct qed_fcoe_info` stores a spinlock protecting connection resources and a `free_list` of reusable FCoE connection objects.
- When `CONFIG_QED_FCOE` is enabled, the header declares `qed_fcoe_alloc`, `qed_fcoe_setup`, `qed_fcoe_free`, and `qed_get_protocol_stats_fcoe`.
- When FCoE is disabled, inline stubs return `-EINVAL` for allocation and no-op for setup, free, and protocol statistics.
- `qed_get_protocol_stats_fcoe` fills `struct qed_mcp_fcoe_stats` and accepts an `is_atomic` hint so callers can respect sleeping constraints.

## Control Flow
- During resource allocation, `qed_dev.c` calls `qed_fcoe_alloc` for FCoE-personality hardware functions.
- During resource setup, `qed_fcoe_setup` initializes locks and task contexts after the context manager is available.
- During resource free, `qed_fcoe_free` drains reusable connection state and releases per-hwfn FCoE info.
- Management/statistics paths call `qed_get_protocol_stats_fcoe` to translate firmware FCoE counters into MCP-facing statistics.
- If the kernel is built without FCoE support, the stubbed functions allow shared code to compile while preventing actual FCoE allocation.

## Dependencies
- Includes Linux type, list, slab, spinlock, QED FCoE public interface, QED chain, and internal QED, HSI, MCP, and slowpath headers.
- Depends on `struct qed_hwfn`, `struct qed_dev`, `struct qed_mcp_fcoe_stats`, and FCoE client structures from included QED headers.
- The enabled prototypes are implemented in `qed_fcoe.c`; the disabled branch is self-contained in this header.

## Integration Points
- This header is included by `qed_dev.c` so the generic resource lifecycle can call FCoE hooks without duplicating configuration guards.
- It is included by `qed_fcoe.c` for the shared `struct qed_fcoe_info` definition and exported function declarations.
- The statistics API integrates storage counters with MCP protocol-stat reporting.

## Risks
- The disabled stub for `qed_fcoe_alloc` returns `-EINVAL`; if a system reports FCoE personality while the driver is built without FCoE support, resource allocation should fail clearly.
- `struct qed_fcoe_info` only contains synchronization and a free list; connection object lifetime rules live in `qed_fcoe.c`, so consumers must not manipulate the list directly.
- Callers of the stats helper must pass the correct atomic-context hint because the implementation conditionally acquires a PTT without sleeping.

## Test/Build Signals
- Compile both `CONFIG_QED_FCOE=y/m` and `CONFIG_QED_FCOE=n` configurations to verify real prototypes and stubs remain compatible with `qed_dev.c`.
- FCoE-enabled runtime tests should validate allocation/setup/free ordering through a normal probe/remove cycle.
- FCoE-disabled tests should verify an FCoE personality fails resource allocation rather than proceeding with missing support.
