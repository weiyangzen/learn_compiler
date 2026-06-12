# Research: sources/linux/drivers/net/ethernet/qlogic/qlcnic/qlcnic_dcb.h

## Purpose

This header defines the qlcnic DCB abstraction used by the rest of the driver. It provides the optional `qlcnic_register_dcb()` declaration or no-op stub, the DCB ops table, the per-adapter DCB object, and inline wrappers that safely dispatch through the selected ops implementation.

## Important APIs/Data Structures

- `QLCNIC_DCB_STATE` and `QLCNIC_DCB_AEN_MODE` are bit positions stored in `struct qlcnic_dcb::state` for enabled DCB state and in-progress asynchronous-event handling.
- `struct qlcnic_dcb_ops` contains function pointers for hardware capability query, CEE parameter query, DCBNL op initialization, AEN handling, CEE config refresh, info refresh, attach, and free.
- `struct qlcnic_dcb` stores firmware parameter storage, adapter back-pointer, delayed work item, workqueue, selected ops, mapped config, and state bits.
- Inline wrappers include `qlcnic_dcb_get_hw_capability()`, `qlcnic_dcb_free()`, `qlcnic_dcb_attach()`, `qlcnic_dcb_query_hw_capability()`, `qlcnic_dcb_get_info()`, `qlcnic_dcb_query_cee_param()`, `qlcnic_dcb_get_cee_cfg()`, `qlcnic_dcb_aen_handler()`, `qlcnic_dcb_init_dcbnl_ops()`, and `qlcnic_dcb_enable()`.

## Control Flow

- When `CONFIG_QLCNIC_DCB` is enabled, callers can register a real DCB object with `qlcnic_register_dcb()`. When it is disabled, registration is an inline no-op returning success.
- Callers interact through inline wrappers rather than directly dereferencing ops. Each wrapper checks that the DCB object and corresponding callback exist before invoking it.
- Unsupported or missing callbacks return `-EOPNOTSUPP` for query/attach-style operations and silently do nothing for void operations.
- `qlcnic_dcb_enable()` intentionally treats a missing DCB object as success by returning `0`, allowing non-DCB builds or skipped SR-IOV VF DCB registration to continue initialization.

## Dependencies

- Assumes `struct qlcnic_adapter`, `struct qlcnic_dcb_mbx_params`, and `struct qlcnic_dcb_cfg` are declared elsewhere before this header is fully consumed.
- Uses kernel delayed work and workqueue types through the included driver/kernel headers in includers.
- Depends on errno constants such as `-EOPNOTSUPP` and config symbol `CONFIG_QLCNIC_DCB`.

## Integration Points

- `qlcnic_dcb.c` provides the real ops implementations and registration body behind this interface.
- The 83xx init/recovery path uses `qlcnic_dcb_enable()`, `qlcnic_dcb_get_info()`, and `qlcnic_dcb_free()` without needing to branch on DCB build support.
- Firmware AEN handlers elsewhere can call `qlcnic_dcb_aen_handler()` without knowing whether the current adapter has DCB support or which chip-specific ops table is selected.
- DCBNL exposure is initialized through `qlcnic_dcb_init_dcbnl_ops()` after capability state is known.

## Risks

- The wrappers guard for a missing callback but not for a malformed ops pointer where `dcb->ops` itself is `NULL`; registration must set it before wrappers are used.
- A disabled DCB build reports successful registration and enablement as no-ops, so runtime validation must consider kernel configuration.
- `qlcnic_dcb_enable(NULL)` returning success is convenient for optional support but can hide skipped DCB setup unless callers separately inspect `adapter->dcb`.

## Test/Build Signals

- Build signal: with `CONFIG_QLCNIC_DCB=y`, `qlcnic_register_dcb()` must resolve to the implementation in `qlcnic_dcb.c`; without it, the inline stub should keep callers compiling.
- Runtime signal: wrapper calls should return `-EOPNOTSUPP` only when a DCB object exists but lacks the requested operation.
- AEN/teardown signal: `QLCNIC_DCB_AEN_MODE` and `QLCNIC_DCB_STATE` are the expected state bits to observe during DCB event processing and DCBNL exposure.
