# Research: sources/linux/drivers/net/wireless/ath/ath12k/reg.h

## Purpose

This header defines ath12k regulatory data structures, firmware status enums, DFS/country-code enums, and the public regulatory APIs used by WMI, MAC, and core code.

## Important APIs/Data Structures

- `enum ath12k_dfs_region` maps firmware DFS regions before conversion to nl80211 DFS regions.
- `enum ath12k_reg_cc_code` records firmware country-code set status.
- `struct ath12k_reg_rule` is the firmware-derived regulatory rule format with frequency range, bandwidth, power, flags, and PSD information.
- `struct ath12k_reg_info` stores one firmware regulatory event, including 2 GHz/5 GHz rules and extended 6 GHz AP/client rule matrices.
- `enum ath12k_reg_phy_bitmap` carries firmware phy restrictions for HE/EHT.
- `enum ath12k_reg_status` tells callers whether to process, drop, or fallback for a regulatory event.
- Public functions initialize/free regulatory state, build/apply regdomains, update firmware channel lists, reset/free event info, validate events, handle channel lists, and convert AP power types.

## Control Flow

WMI parsing fills `struct ath12k_reg_info` and uses the validation/build/handle APIs. MAC/core initialization calls regulatory init and default update paths. Runtime user or firmware changes queue update work and channel-list work using the functions declared here.

## Dependencies

- Linux regulatory types from `<net/regulatory.h>` and kernel basics.
- ath12k core/radio types by forward declaration.
- WMI regulatory enums such as 6 GHz AP/client types and vdev types from included driver context.

## Integration Points

- WMI regulatory event parsing owns `struct ath12k_reg_info` allocation and passes it into these APIs.
- MAC wiphy setup uses `ath12k_reg_init()`.
- Firmware channel programming uses `ath12k_reg_update_chan_list()`.
- 6 GHz AP/client behavior integrates through `ath12k_reg_ap_pwr_convert()` and the 6 GHz rule arrays in `struct ath12k_reg_info`.

## Risks

- `struct ath12k_reg_info` owns many dynamically allocated rule arrays; callers must pair it with `ath12k_reg_reset_reg_info()`/`ath12k_reg_free()` to avoid leaks.
- Array dimensions for AP/client 6 GHz rules depend on WMI max constants; mismatched firmware assumptions can lead to missing rules or allocation errors.
- Country-code and validation status enums must track firmware protocol values.

## Test/Build Signals

- Build signal: WMI event parsing, MAC init, and regulatory implementation agree on struct fields and prototypes.
- Runtime signal: default and user-triggered regulatory updates build valid `ieee80211_regdomain` objects, update channel lists, and cleanly free regulatory memory during teardown.
