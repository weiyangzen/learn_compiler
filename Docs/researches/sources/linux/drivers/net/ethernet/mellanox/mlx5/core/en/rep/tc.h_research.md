# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/rep/tc.h

## Purpose
Declares representor TC offload APIs and disabled-config fallbacks.

## Important APIs/Data Structures
Under `CONFIG_MLX5_CLS_ACT`, exports TC eswitch init/cleanup, indirect netdevice event register/unregister, enable/disable, port-affinity event handling, encap flow update/attach/detach, TC setup, and receive processing. It includes `en_tc.h` and `en_rep.h` for TC and representor types.

## Control Flow
Representor lifecycle initializes TC state, registers indirect callbacks, enables reoffload work, uses setup callbacks for TC blocks, and calls receive processing from RX completion handling. Cleanup unregisters callbacks and destroys shared TC flow table state.

## Dependencies
Depends on cls_act support for real implementation. Stub functions provide no-op lifecycle and fallback receive behavior that sends skbs to GRO when TC offload support is disabled.

## Integration Points
Included by representor RX and lifecycle code, neighbour tracking, and TC setup paths. The receive hook is the boundary between hardware CQE metadata and skb delivery.

## Risks
Disabled-config stubs change behavior: TC setup returns `-EOPNOTSUPP`, port-affinity event returns `NOTIFY_DONE`, and receive bypasses metadata restoration. Callers must be prepared for unsupported TC offload.

## Test/Build Signals
Build with cls_act enabled and disabled. Runtime coverage includes representor TC offload setup and fallback receive behavior without cls_act.
