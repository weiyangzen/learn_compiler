# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_prototype.h

## Purpose

`iavf_prototype.h` declares shared-code functions used by the iavf driver before or outside standard operation tables. It is mainly the contract for Admin Queue setup, AQ command submission/cleanup, debug helpers, RSS AQ commands, VF resource parsing, and virtchnl message send-to-PF support.

## Important APIs/Data Structures

- `iavf_init_adminq()` and `iavf_shutdown_adminq()` initialize and tear down Admin Send Queue/Admin Receive Queue resources.
- `iavf_clean_arq_element()` drains one Admin Receive Queue event into `struct iavf_arq_event_info`.
- `iavf_asq_send_command()` sends one Admin Send Queue descriptor plus optional buffer.
- `iavf_asq_done()` checks whether pending ASQ work has completed.
- `iavf_debug_aq()` logs AQ descriptor/buffer content under a debug mask.
- `iavf_check_asq_alive()` checks whether the ASQ remains usable.
- `iavf_aq_queue_shutdown()` requests queue shutdown, with an unloading flag.
- `iavf_stat_str()` converts internal status codes to readable strings.
- `iavf_aq_set_rss_lut()` and `iavf_aq_set_rss_key()` program RSS through AQ.
- `iavf_vf_parse_hw_config()` parses `struct virtchnl_vf_resource` into hardware configuration.
- `iavf_aq_send_msg_to_pf()` sends a virtchnl operation, status, and optional payload to the PF through AQ.

## Control Flow

This header has no implementation. It defines the call contract used by the main driver state machine:

1. Startup/reset initializes AdminQ.
2. The driver sends virtchnl messages to the PF through `iavf_aq_send_msg_to_pf()` or helpers built on it.
3. The adminq task drains ARQ events with `iavf_clean_arq_element()`.
4. Completion handling interprets PF responses and updates adapter state.
5. Shutdown/remove/reset tear down AdminQ with `iavf_shutdown_adminq()` or queue-shutdown helpers.

RSS programming has two possible paths declared here: AQ key/LUT setters can be called directly when supported, while PF-mediated RSS commands are declared elsewhere.

## Dependencies

- Includes `iavf_type.h` and `iavf_alloc.h` for hardware, AQ, status, and allocation types.
- Includes `linux/avf/virtchnl.h` for PF/VF operation and resource structures.
- Uses AdminQ descriptor type `struct libie_aq_desc`, ARQ event info, ASQ command details, RSS key data, `struct iavf_hw`, and virtchnl status/operation enums.

## Integration Points

- `iavf_main.c` uses AdminQ init/shutdown in startup, reset, disable, and remove paths.
- `iavf_main.c` uses `iavf_clean_arq_element()` in `iavf_adminq_task()` and `iavf_asq_done()` in watchdog, init, and remove/reset checks.
- RSS direct-AQ configuration in `iavf_main.c` calls `iavf_aq_set_rss_key()` and `iavf_aq_set_rss_lut()`.
- Virtchnl send helpers throughout the driver are built on `iavf_aq_send_msg_to_pf()`.
- Status string conversion is used for diagnostic messages around AQ failures.

## Risks

- This header is a shared contract; signature drift between declarations and implementations will break build.
- Callers often assume AdminQ is initialized and PF communication is alive. Reset and PF failure paths must guard these calls carefully.
- `iavf_asq_done()` is used as a coarse progress check. Misinterpreting it can lead to retry loops or premature state transitions.
- Virtchnl messages depend on exact payload length and operation code agreement with the PF.

## Test/Build Signals

- Module/kernel build validates all declarations against implementations and current virtchnl/libie AdminQ types.
- Runtime signals include successful API version negotiation, VF resource retrieval, AdminQ event handling, RSS programming, and clean shutdown.
- Fault testing should cover AdminQ init failure, ASQ timeout, ARQ errors, PF unsupported operations, and reset during pending AQ commands.
