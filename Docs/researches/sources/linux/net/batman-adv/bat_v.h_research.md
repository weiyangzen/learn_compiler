# Research: sources/linux/net/batman-adv/bat_v.h

## Purpose
`bat_v.h` declares BATMAN V initialization and resource hooks, with no-op stubs when BATMAN V support is disabled.

## Important APIs/Data Structures
The real APIs are `batadv_v_init`, `batadv_v_hardif_init`, `batadv_v_mesh_init`, and `batadv_v_mesh_free`. They operate on `struct batadv_hard_iface` and `struct batadv_priv`.

## Control Flow
With `CONFIG_BATMAN_ADV_BATMAN_V`, callers invoke the real BATMAN V initialization and per-interface/per-mesh setup. Without the option, all functions either return success or do nothing, allowing generic BATMAN-adv code to call them unconditionally.

## Dependencies
It includes `main.h` for BATMAN-adv private structures and depends on the `CONFIG_BATMAN_ADV_BATMAN_V` Kconfig symbol.

## Integration Points
Module initialization and hard-interface/mesh setup code include this header. `bat_v.c` implements the real functions. The Makefile includes BATMAN V objects only when the same Kconfig symbol is enabled.

## Risks
Stub and real prototypes must remain identical or disabled builds will fail. Stubs returning success mean callers cannot rely on these functions to prove BATMAN V is actually available; algorithm registration is the true availability signal.

## Test/Build Signals
Build matrix should include BATMAN V on and off. Runtime signal when enabled is registered `BATMAN_V`; when disabled, no BATMAN V algorithm should be dumpable while generic code still links.
