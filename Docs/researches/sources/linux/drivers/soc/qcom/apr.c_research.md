# Research: sources/linux/drivers/soc/qcom/apr.c

## Purpose
This file implements the Qualcomm APR/GPR packet router bus over RPMSG. It creates APR/GPR service devices from device tree, routes received packets to registered service drivers or dynamic GPR ports, and exports send/register helpers.

## Important APIs/Data Structures
`struct packet_router` stores the RPMSG endpoint, service IDR, RX workqueue/list, PDR handle, destination domain, and router type. `struct apr_rx_buf` stores copied inbound packets for deferred processing. Exported APIs include `apr_send_pkt()`, `gpr_alloc_port()`, `gpr_free_port()`, `gpr_send_pkt()`, `gpr_send_port_pkt()`, `__apr_driver_register()`, and `apr_driver_unregister()`. The exported `aprbus` bus type provides matching, probing, uevents, and removal for `apr_device` clients.

## Control Flow
`apr_init()` registers `aprbus` and the RPMSG driver. `apr_probe()` allocates a router, reads `qcom,domain` or deprecated `qcom,apr-domain`, creates a single-thread RX workqueue, initializes PDR, IDR, locks, and registers device-tree child services. `apr_callback()` copies inbound RPMSG data into an RX list and schedules work. `apr_rxwq()` dispatches to APR or GPR packet parsers, which validate headers and call either the bound APR driver's callback or a GPR port callback. PDR status changes add or remove service devices tied to protection-domain paths.

## Dependencies
The driver depends on RPMSG, OF child nodes, IDR allocation, spinlocks, workqueues, PDR helpers, and APR/GPR public headers. Kconfig requires `RPMSG` and `NET` and selects `QCOM_PDR_HELPERS`.

## Integration Points
Audio and DSP service drivers register as APR bus drivers and bind to generated APR/GPR service devices. Device-tree child nodes provide service IDs through `reg` and optional `qcom,protection-domain` tuples. RPMSG supplies the underlying transport endpoint, and PDR tracks remote protection-domain availability.

## Risks
Inbound packets are copied in atomic context and deferred, so allocation failures drop packets. Header validation is strict and invalid service IDs return errors without delivery. Service registration and dynamic GPR ports share the same IDR, so ID collisions or missing cleanup can break routing. PDR-driven device removal can race with clients if they do not handle service disappearance cleanly.

## Test/Build Signals
Build with `CONFIG_QCOM_APR=y/m`. Runtime validation should cover APR and GPR compatibles, service-device creation from DT, packet send return sizes, invalid packet rejection, dynamic GPR port allocation/free, PDR up/down transitions, and module unload cleanup of bus and RPMSG driver.
