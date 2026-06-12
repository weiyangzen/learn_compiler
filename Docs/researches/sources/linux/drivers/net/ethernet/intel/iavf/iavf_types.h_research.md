# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_types.h

## Purpose
`iavf_types.h` defines the IAVF PTP-specific state structures shared across the PTP implementation, virtchnl messaging, and Rx timestamp data path. It is separate from the broader hardware descriptor definitions in `iavf_type.h`.

## Important APIs/Data Structures
`struct iavf_ptp_aq_cmd` is a queued virtchnl PTP command containing a list node, 16-bit `enum virtchnl_ops` opcode, message length, and counted flexible message buffer. `struct iavf_ptp` stores the PHC wait queue, PF-reported `virtchnl_ptp_caps`, `ptp_clock_info`, registered `ptp_clock`, queued AQ command list, cached PHC time and update jiffies, command-list mutex, saved `kernel_hwtstamp_config`, and a one-bit `phc_time_ready` flag.

## Control Flow
This header has no executable flow. The declared state is manipulated by `iavf_ptp.c` for clock registration, PHC reads, timestamp configuration, and command queuing, and by `iavf_virtchnl.c` for sending queued PTP commands and processing PF responses.

## Dependencies
The file includes itself by name, which appears unusual and is neutralized by the include guard once active. It also includes `<linux/avf/virtchnl.h>` for virtchnl opcodes and PTP capability/message structures, and `<linux/ptp_clock_kernel.h>` for PTP clock types. It uses kernel list, mutex, wait queue, and hwtstamp configuration types.

## Integration Points
`iavf_ptp.h` includes this header, making the PTP state available to the rest of the driver. `struct iavf_ring` in `iavf_txrx.h` holds a `struct iavf_ptp *ptp` pointer so Rx timestamp code can extend descriptor timestamps. `iavf_virtchnl_send_ptp_cmd()` consumes `aq_cmds` and `aq_cmd_lock`, while PF `GET_TIME` completion updates `cached_phc_time` and wakes `phc_time_waitqueue`.

## Risks
The self-include is unconventional and could confuse maintainers, though the guard prevents recursion. `v_opcode:16` assumes virtchnl opcodes fit in 16 bits. The flexible array is sized by `msglen`, so all allocations and sends must use matching lengths. Wait queue and mutex initialization is not shown in this file, so users must ensure `struct iavf_ptp` is initialized before command queuing or PHC reads.

## Test/Build Signals
Build signals include successful compilation of PTP-enabled paths using `struct iavf_ptp`. Runtime signals include valid queued command send/free behavior, no wait queue or mutex misuse, successful PF PTP capability storage, and cached PHC updates waking blocked PHC readers.
