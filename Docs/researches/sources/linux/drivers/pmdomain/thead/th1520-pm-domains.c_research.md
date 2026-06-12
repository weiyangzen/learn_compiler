# Research: sources/linux/drivers/pmdomain/thead/th1520-pm-domains.c

## Purpose
This driver registers T-HEAD TH1520 AON-controlled power islands as generic PM domains. It talks to AON firmware for power updates and creates auxiliary devices for related GPU power sequencing and reboot functionality.

## Important APIs/data structures
- `struct th1520_power_domain` wraps a genpd, an AON channel, and the AON resource ID.
- `struct th1520_power_info` maps Linux domain slots to names, AON resource IDs, and a disabled flag.
- `th1520_pd_ranges[]` defines audio, video, NPU, GPU, and DSP domains; audio is intentionally disabled due to an AON firmware stability issue.
- `th1520_pd_power_on()` and `th1520_pd_power_off()` call `th1520_aon_power_update()`.
- `th1520_pd_xlate()` maps devicetree domain arguments to domains by AON resource ID.
- `th1520_pd_pwrseq_gpu_init()` and `th1520_pd_reboot_init()` create auxiliary devices.

## Control flow
Probe initializes the AON channel, allocates the onecell domain array, creates every non-disabled domain, assigns the AON channel, and stores it at the fixed index matching `th1520_pd_ranges[]`. It then forces all non-disabled domains off, registers an OF onecell provider with custom xlate, initializes an optional GPU power-sequencer auxiliary device when `reset-names` contains `gpu-clkgen`, and creates a reboot auxiliary device. Error paths delete the provider, remove genpds, and deinitialize AON.

## Dependencies
The file depends on the TH1520 AON firmware protocol, generic PM domains, devicetree power bindings, the auxiliary bus, and platform device probing. It includes `dt-bindings/power/thead,th1520-power.h` for domain and AON resource identifiers.

## Integration points
The platform driver matches `thead,th1520-aon`, publishes power domains through OF genpd, and lets consumers use binding IDs. Auxiliary devices named `pwrseq-gpu` and `reboot` are spawned for other drivers that hang off the AON controller. The genpd provider suppresses bind attributes because domains cannot be removed safely while in use.

## Risks
The fixed array has disabled holes; cleanup loops that assume all indexes are populated can dereference null entries if error indexes are not handled carefully. Forcing all domains off at probe can disrupt firmware or bootloader-enabled hardware if consumers are not ready. Audio remains disabled because direct firmware power control is known to trigger instability. The xlate callback must skip disabled slots before dereferencing domains.

## Test/build signals
Build requires `CONFIG_TH1520_PM_DOMAINS` and AON protocol symbols. Runtime signals include successful `th1520_aon_init()`, provider registration, optional GPU sequencer creation when described in DT, and no AON errors while toggling domains. Audio domain requests should fail rather than reaching firmware.
