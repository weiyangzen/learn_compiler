# Research: sources/linux/drivers/soc/qcom/pmic_glink.c

## Purpose
This file is the core Qualcomm PMIC GLINK transport driver. It binds a platform device to auxiliary PMIC GLINK clients, attaches to the RPMSG channel, tracks charger PD state through PDR when available, routes incoming owner messages to registered clients, and exports send/client registration helpers.

## Important APIs/data structures
Exported APIs are `devm_pmic_glink_client_alloc()`, `pmic_glink_client_register()`, and `pmic_glink_send()`. `struct pmic_glink` stores the platform device, optional PDR handle, current RPMSG endpoint, SoC data, auxiliary devices for altmode/power-supply/UCSI, state locks, client state, PDR state, endpoint availability, and client list. `struct pmic_glink_client` stores owner ID, callback, PDR-state callback, private data, and list node. `struct pmic_glink_data` selects auxiliary client mask and optional charger PD service name/path.

## Control flow
The platform probe allocates `pmic_glink`, initializes locks and clients, reads match data, allocates a PDR handle, creates enabled auxiliary devices, optionally adds a charger PD lookup, and publishes the singleton `__pmic_glink`. The RPMSG probe finds that singleton, stores the endpoint, derives whether PDR is available from the rpmsg ID, and updates client-visible state. RPMSG remove clears the endpoint and may force state down.

Incoming RPMSG data is length-checked for a PMIC GLINK header, then dispatched to all registered clients whose owner ID matches the message owner. `pmic_glink_send()` serializes with state updates, rejects missing endpoints, retries `rpmsg_send()` on `-EAGAIN` until a 5 second timeout, and returns the transport result. State changes combine endpoint and PDR state before invoking each client's PDR notification callback.

## Dependencies
The driver depends on RPMSG, auxiliary bus, OF match data, Qualcomm PDR helpers, PMIC GLINK public header definitions, spinlocks, mutexes, and devres. It registers both a platform driver and an RPMSG driver from module init.

## Integration points
Auxiliary child drivers use `devm_pmic_glink_client_alloc()` from their auxiliary device, then call `pmic_glink_client_register()`. `pmic_glink_altmode.c` is one such client. Device tree compatible strings select ADSP or SOCCP behavior, and RPMSG channel names are `PMIC_RTR_ADSP_APPS` and `PMIC_RTR_SOCCP_APPS`.

## Risks
The singleton coupling means RPMSG probe order and platform probe order must align; RPMSG probe fails if no platform instance exists. Client callbacks are invoked under `client_lock`, so callbacks must avoid re-entering list mutation paths or sleeping in ways that violate spinlock expectations. State notification updates `client_state` after callbacks, so callbacks see the new state as an argument, not necessarily in shared state. PDR handle allocation is mandatory even for SoC data that does not supply a charger PD service path.

## Test/build signals
Build coverage should include auxiliary bus, RPMSG, PDR, and PMIC GLINK public headers. Runtime signals include successful platform and RPMSG driver registration, auxiliary device creation, RPMSG endpoint attachment, PDR lookup success on ADSP platforms, state notifications to clients, and successful owner-routed message dispatch.
