# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/hw.h

## Purpose
This small header declares the Wi-Fi 7 hardware initialization entry point for ath12k and forward-declares `struct ath12k_base`.

## Important APIs/data structures
`int ath12k_wifi7_hw_init(struct ath12k_base *ab)` is the only API. It is implemented in `hw.c` and selects hardware parameters, mac80211 ops, and HAL initialization based on the hardware revision already stored in `ab`.

## Control flow
The header has no control flow. It allows bus-specific code, notably PCI probe code in this subset, to call into hardware-family initialization after identifying the device and setting `ab->hw_rev`.

## Dependencies
The header intentionally avoids including the full ath12k base definition by using a forward declaration. Callers need the actual `struct ath12k_base` definition from core headers before dereferencing the object.

## Integration points
`pci.c` includes this header and calls `ath12k_wifi7_hw_init()` after it maps PCI device IDs and SoC hardware versions to ath12k hardware revisions. Other bus frontends could reuse the same entry point once they have an initialized `ath12k_base`.

## Risks
Because the API assumes `ab->hw_rev` and related bus state are already valid, callers that invoke it too early will select the wrong params or fail with unsupported hardware. The minimal header gives little compile-time guidance beyond the function signature.

## Test/build signals
Build validates the declaration against `hw.c`. Probe tests should confirm the caller sets `ab->hw_rev` correctly before calling the init function.
