# Research: sources/linux/drivers/net/wireless/intel/ipw2x00/libipw_module.c

## Purpose
`libipw_module.c` is the module entry point and device allocator for the `libipw` common 802.11 stack. It allocates `net_device`/`libipw_device` instances, initializes network cache and crypto state, manages debug procfs state, and registers built-in crypto algorithms at module load.

## Important APIs/Data Structures
Exported APIs are `alloc_libipw()`, `free_libipw()`, and `libipw_networks_age()`. Internal helpers include `libipw_networks_allocate()`, `libipw_networks_free()`, and `libipw_networks_initialize()`. Module lifecycle functions are `libipw_init()` and `libipw_exit()`. It also defines an empty `cfg80211_ops`, a private wiphy marker, and optional debug proc handlers for `/proc/net/ieee80211/debug_level`.

## Control Flow
`alloc_libipw()` allocates an Ethernet netdev with `libipw_device` plus driver private storage, optionally creates a wiphy for station/adhoc modes, allocates `MAX_NETWORK_COUNT` cached network records, initializes lists and defaults, sets host crypto/decryption defaults, initializes the device spinlock and crypto info, and returns the netdev. `free_libipw()` frees crypto state, network cache, optional wiphy, and netdev. Module init optionally creates debug procfs entries, prints version/copyright, then initializes crypto providers in order: NULL, CCMP, TKIP, WEP; errors unwind in reverse. Module exit removes debug procfs entries and unregisters crypto providers.

## Dependencies
This file depends on Linux module infrastructure, netdevice allocation, cfg80211 wiphy allocation, procfs/seq_file for debug builds, net namespace proc roots, and all `libipw_crypto_*` init/exit functions.

## Integration Points
ipw2x00 drivers call `alloc_libipw()` and populate callbacks/driver-private data through `libipw_priv()`. `libipw_rx.c` and `libipw_wx.c` depend on the initialized network lists. Crypto users depend on the registry initialization performed here. Debug macros in `libipw.h` depend on `libipw_debug_level` exported here when `CONFIG_LIBIPW_DEBUG` is enabled.

## Risks
Allocation failure paths must keep wiphy, netdev, and network-cache ownership balanced. Crypto init order is explicit and the header says it must be called in listed order. Debug procfs setup can fail module load under debug config. `libipw_networks_age()` subtracts jiffies from scan timestamps under lock, intentionally aging entries but potentially surprising callers that pass large values.

## Test/Build Signals
Build signals include module compilation with and without `CONFIG_LIBIPW_DEBUG`. Runtime signals include successful `libipw` module insertion/removal, wiphy allocation for non-monitor devices, no leaks on allocation failure, functioning `/proc/net/ieee80211/debug_level` in debug builds, and successful crypto provider registration.
