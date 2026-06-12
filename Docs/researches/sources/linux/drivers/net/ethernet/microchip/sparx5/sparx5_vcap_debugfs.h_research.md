# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_vcap_debugfs.h

## Purpose

This header declares the Sparx5 VCAP debugfs port-information callback when debugfs is enabled and provides a no-op inline replacement otherwise. It lets the VCAP implementation register one callback without scattering `CONFIG_DEBUG_FS` conditionals through the implementation file.

## Important APIs/data structures

- `int sparx5_port_info(struct net_device *ndev, struct vcap_admin *admin, struct vcap_output_print *out)` is declared for debugfs-enabled builds.
- The no-debugfs inline `sparx5_port_info()` returns `0`, preserving the `vcap_operations.port_info` callback shape.
- Includes `linux/netdevice.h`, `vcap_api.h`, and `vcap_api_client.h` for the callback's parameter types.

## Control flow

With `CONFIG_DEBUG_FS`, calls are linked to the real implementation in `sparx5_vcap_debugfs.c`. Without `CONFIG_DEBUG_FS`, calls compile to a trivial inline function that performs no output and returns success.

## Dependencies

- Depends on `CONFIG_DEBUG_FS` to select the real implementation.
- Depends on common VCAP API client types and Linux `struct net_device`.
- Depends on `sparx5_vcap_impl.c` registering the callback through `sparx5_vcap_ops`.

## Integration points

- Included by `sparx5_vcap_impl.c` so `.port_info = sparx5_port_info` is always valid.
- The real implementation integrates with common VCAP debugfs creation; the stub supports builds where debugfs code is omitted.
- Keeps Sparx5 VCAP initialization independent from debugfs build mode.

## Risks

- In non-debugfs builds the callback silently succeeds, so callers must not infer that diagnostic output exists from the return value alone.
- If the function signature changes in common VCAP debugfs/client code, both the real and stub declarations must be updated together.
- The header includes common VCAP headers directly; include path or config changes in the VCAP library can affect Sparx5 build coverage.

## Test/build signals

- Build with `CONFIG_DEBUG_FS=y` validates the external declaration and real implementation.
- Build with `CONFIG_DEBUG_FS=n` validates the inline fallback and that no debugfs object is required for linkage.
- Runtime validation for this header specifically is indirect: debugfs builds should produce port VCAP info, while non-debugfs builds should initialize VCAP without missing-symbol errors.
