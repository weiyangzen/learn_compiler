# Research: sources/linux/drivers/net/ipa/ipa_qmi.c

## Purpose
`ipa_qmi.c` implements the AP/modem QMI handshake needed before normal IPA modem operation. It hosts an AP-side QMI service for modem requests and acts as a client of the modem IPA QMI service to send modem initialization parameters.

## Important APIs/Data Structures
Public APIs are `ipa_qmi_setup()` and `ipa_qmi_teardown()`. The implementation uses `struct ipa_qmi` fields for client/server handles, modem QRTR address, init work, and readiness flags. Message structures and encoding arrays come from `ipa_qmi_msg.h`.

## Control Flow
Setup initializes the AP QMI server, publishes the AP service, initializes the client handle, sets up work for INIT_DRIVER, and registers a lookup for the modem service. When the modem server appears, `ipa_client_new_server()` records its QRTR address and schedules `ipa_client_init_driver_work()`. That worker builds/reuses an INIT_DRIVER request containing memory ranges, route/filter table info, AP control endpoint, stats regions, and UC reload state, sends it to the modem, and waits up to 60 seconds for a response.

The AP server handles modem `INDICATION_REGISTER` and `DRIVER_INIT_COMPLETE` requests by sending success responses and updating readiness flags. `ipa_qmi_ready()` starts normal modem operation only when modem and microcontroller readiness are both true. On initial boot it also requires that the modem requested and received the `INIT_COMPLETE` indication.

## Dependencies
Dependencies include QRTR/QMI core, IPA memory lookup, endpoint name mapping, modem start, IPA version, modem route count, and microcontroller loaded state. It also depends on statically described QMI element arrays.

## Integration Points
`ipa_main.c` starts QMI at the end of `ipa_setup()` and tears it down during setup teardown. `ipa_modem.c` is started by QMI readiness. `ipa_mem.c` and endpoint initialization must already have populated memory offsets and endpoint IDs before the INIT_DRIVER request is built.

## Risks
The INIT_DRIVER request is a static object reused across boots; only `skip_uc_load` is refreshed every time. Changes to memory layout after first construction would not be reflected. Initial boot readiness requires indication delivery; missing modem request can stall startup. QMI transaction errors require cancellation to avoid stale transactions.

## Test/Build Signals
Runtime logs report errors sending indication/register responses, preparing/sending INIT_DRIVER, and waiting for response. Successful modem netdev creation after QMI readiness is the primary integration signal. Build signals include QMI message array linkage and struct-field alignment with `ipa_qmi_msg.h`.
