# Research: sources/linux/drivers/net/wireguard/generated/netlink.h

## Purpose
This generated header exposes the WireGuard YNL-generated generic-netlink policy arrays, operation table, and callback prototypes used by the manual netlink implementation.

## Important APIs/Data Structures
- `wireguard_wgallowedip_nl_policy[]` and `wireguard_wgpeer_nl_policy[]` declarations.
- `wireguard_nl_ops[2]` declaration for the generic-netlink split ops.
- Prototypes for `wg_get_device_start()`, `wg_get_device_done()`, `wg_get_device_dumpit()`, and `wg_set_device_doit()`.

## Control Flow
The header has no runtime flow. It connects generated dispatch declarations to the definitions in `generated/netlink.c` and the callback implementations in `netlink.c`.

## Dependencies
It includes netlink/genetlink APIs, the WireGuard UAPI header, and Linux time types.

## Integration Points
- Included by `netlink.c` so the `genl_family` can point at `wireguard_nl_ops`.
- Provides callback prototypes that the generated op table expects to resolve.
- Must match the generated C file and UAPI family definitions.

## Risks
- It is generated code; direct edits are not durable.
- Prototype drift would produce compile errors or, worse, mismatched generated/manual netlink behavior.
- Consumers should not duplicate policy details outside this generated contract.

## Test/Build Signals
- Build failures catch missing callbacks or policy symbols.
- Regeneration comments document the expected YNL maintenance path.
