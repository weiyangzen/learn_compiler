# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy_shim.c

## Purpose
This file implements the brcmsmac PHY shim, a narrow translation layer between the PHY code and the higher driver state. It gives PHY code access to timers, interrupt control, shared memory, MAC/PHY clocking, ucode wake overrides, template RAM, and object memory without exposing the full `brcms_hardware` and `brcms_info` internals.

## Important APIs/Data Structures
`struct phy_shim_info` stores the three backing handles: `struct brcms_hardware *wlc_hw`, `struct brcms_c_info *wlc`, and `struct brcms_info *wl`. Lifecycle is handled by `wlc_phy_shim_attach` and `wlc_phy_shim_detach`.

The exported shim calls include timer helpers (`wlapi_init_timer`, `wlapi_free_timer`, `wlapi_add_timer`, `wlapi_del_timer`), interrupt helpers (`wlapi_intrson`, `wlapi_intrsoff`, `wlapi_intrsrestore`), shared-memory helpers (`wlapi_bmac_write_shm`, `wlapi_bmac_read_shm`), MAC/PHY control wrappers, template RAM access, rate shared-memory offset lookup, and object-memory copy helpers.

## Control Flow
Attach allocates zeroed shim state with `kzalloc_obj`, stores the supplied handles, and returns the shim pointer. Detach simply frees that allocation. Most runtime calls are direct one-hop dispatchers from a PHY-facing `wlapi_*` name to the relevant brcmsmac core, BMAC, timer, or OS-private helper.

Wake override helpers set or clear `BRCMS_WAKE_OVERRIDE_PHYREG` before PHY register access that requires ucode cooperation. `wlapi_ucode_sample_init` is a placeholder and intentionally has no effect.

## Dependencies
The file includes Linux allocation and mac80211 headers plus local `main.h`, `mac80211_if.h`, and `phy_shim.h`. It depends on BMAC functions, common brcms control functions, timer functions, and constants defined outside this file.

## Integration Points
PHY code calls this API when it needs driver services. The shim is created during PHY/driver setup with the current hardware, common-driver, and OS-private handles. It routes PHY operations into brcmsmac core control paths while preserving the PHY layer's independence from those concrete structures.

## Risks
The shim stores borrowed pointers and performs no runtime validation, so callers must keep lifetime and teardown ordering correct. Timer helpers cast between `wlapi_timer` and `brcms_timer`, which is safe only if those opaque types remain layout-compatible by contract. Several wrappers can affect clocks, interrupts, and ucode wake state, so incorrect call ordering can leave hardware inaccessible or interrupts masked.

## Test/Build Signals
Build coverage comes from compiling `brcmsmac` with PHY support. Useful runtime signals are successful PHY attach/detach, timer creation/cancellation from PHY code, interrupt mask transitions, shared-memory read/write sanity checks, MAC suspend/enable sequences, template RAM writes, and object-memory copy validation.
