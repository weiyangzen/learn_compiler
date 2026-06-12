# Research: sources/linux/drivers/net/wireless/ti/wlcore/vendor_cmd.h

## Purpose
`vendor_cmd.h` defines wlcore's TI nl80211 vendor command namespace for smart-config operations. It provides the OUI, command IDs, attribute IDs, event IDs, and the kernel-only registration prototype used by `vendor_cmd.c`.

## Important APIs/Data Structures
- `TI_OUI` is `0x080028`, the vendor ID used for commands and events.
- `enum wlcore_vendor_commands` defines smart-config start, stop, and set-group-key subcommands plus count/max sentinels.
- `enum wlcore_vendor_attributes` defines payload attribute IDs: frequency, PSK, SSID, group ID, and group key, plus count/max sentinels.
- `enum wlcore_vendor_events` defines smart-config sync and decode events.
- Under `__KERNEL__`, `wlcore_set_vendor_commands(struct wiphy *wiphy)` is declared for wiphy registration.

## Control Flow
This header has no runtime control flow. The enumerations become ABI values consumed by `vendor_cmd.c` and userspace nl80211 clients. `MAX_*` sentinels are used as parse bounds, while `NUM_*` values size arrays.

## Dependencies
- Uses `struct wiphy` when built in the kernel.
- Must stay in sync with `vendor_cmd.c` policy and command arrays.
- Userspace tools that issue TI vendor commands depend on these numeric enum values remaining stable.

## Integration Points
- `vendor_cmd.c` maps these command IDs to `wiphy_vendor_command` handlers and event descriptors.
- `wlcore/main.c` invokes `wlcore_set_vendor_commands()` during wiphy setup.
- Lower wl18xx/wl12xx operation tables provide the smart-config implementations reached by the command handlers.

## Risks
- Enum values are implicit and order-dependent; inserting new values in the middle would change the vendor ABI.
- `WLCORE_VENDOR_ATTR_PSK` and `WLCORE_VENDOR_ATTR_SSID` are declared but are not accepted by the policy in `vendor_cmd.c`, so userspace and kernel expectations can drift.
- The header does not document payload formats beyond attribute names; interoperability relies on matching external userspace knowledge.

## Test/Build Signals
- Compile-time signal is straightforward: missing `struct wiphy` visibility or stale prototype use would fail users of this header.
- Runtime signal is visible through nl80211 vendor command enumeration and successful dispatch of the three smart-config commands under TI OUI.
- ABI tests should verify command/attribute/event numeric stability if userspace relies on this header.
