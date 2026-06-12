# Research: sources/linux/drivers/net/ethernet/wangxun/libwx/wx_vf_common.c

## Purpose
`wx_vf_common.c` provides the common netdevice lifecycle for Wangxun VF drivers: suspend/resume/remove, MSI-X IRQ requests, reset, Rx mode, Tx/Rx configuration orchestration, MAC address setting, open/close, watchdog link handling, and reset recovery.

## important APIs/data structures
Exported functions are `wxvf_suspend()`, `wxvf_shutdown()`, `wxvf_resume()`, `wxvf_remove()`, `wx_request_msix_irqs_vf()`, `wx_negotiate_api_vf()`, `wx_reset_vf()`, `wx_set_rx_mode_vf()`, `wx_configure_vf()`, `wx_set_mac_vf()`, `wxvf_watchdog_update_link()`, `wxvf_open()`, `wxvf_close()`, and `wxvf_init_service()`. It uses `struct wx`, `struct wx_q_vector`, mailbox locking, service timers, NAPI, IRQ vectors, and shared ring resource helpers.

## control flow
Probe code initializes service state elsewhere, then `wxvf_open()` allocates resources, configures VF Tx/Rx, requests MSI-X IRQs, sets real queue counts, and enables NAPI/interrupts. Close runs `wxvf_down()`, frees IRQs, and releases resources. The service task checks link updates and reset-needed flags. Reset recovery tears the interface down and back up under `reset_lock` and RTNL.

## Dependencies
This file depends on `wx_type.h`, `wx_mbx.h`, `wx_lib.h`, `wx_vf.h`, `wx_vf_lib.h`, and `wx_vf_common.h`. It also depends on PF mailbox support for reset, xcast, multicast, MACVLAN, MTU, and link state operations.

## integration points
`ngbevf_main.c` wires these functions into `net_device_ops`, PM callbacks, shutdown, remove, and service setup. The code also integrates with shared libwx queue allocation, interrupt cleanup, NAPI, and Tx/Rx descriptor helpers.

## Risks
Open and reinit paths must unwind IRQ and resource allocation in the right order to avoid dangling IRQs or rings. `wx_configure_vf()` calls `wx_configure_rx_vf()` twice in this snapshot, which may be redundant or unintended. Mailbox operations inside Rx mode and MTU configuration depend on PF responsiveness and correct locking.

## test/build signals
Build signal is successful linkage of `ngbevf_main.o` with shared libwx VF helpers. Runtime signals include VF open/close, IRQ request success, service timer execution, link carrier messages, successful reset recovery after PF link/reset events, and clean remove/suspend/resume.
