# Research: sources/linux/drivers/media/common/siano/smsendian.c

## Purpose
`smsendian.c` provides endian conversion helpers for Siano protocol messages on big-endian hosts. On little-endian builds the functions compile to no-ops, matching the little-endian wire/firmware protocol layout.

## Important APIs/Data Structures
The exported helpers are `smsendian_handle_tx_message()`, `smsendian_handle_rx_message()`, and `smsendian_handle_message_header()`. They operate on `struct sms_msg_hdr`, `struct sms_msg_data`, and selected typed responses such as `struct sms_version_res`. Message ids such as `MSG_SMS_DATA_DOWNLOAD_REQ`, `MSG_SMS_GET_VERSION_EX_RES`, `MSG_SMS_DVBT_BDA_DATA`, `MSG_SMS_DAB_CHANNEL`, and `MSG_SMS_DATA_MSG` control conversion exceptions.

## Control Flow
For transmit messages on big-endian systems, the helper converts payload words from little-endian representation to CPU order, with a special case for firmware download requests. For received messages, it converts version response fields selectively, leaves raw data/TS payload messages untouched, and converts generic payload words for other message types. Header conversion separately fixes `msg_type`, `msg_length`, and `msg_flags` before higher layers inspect them.

## Dependencies
The file depends on `asm/byteorder.h`, Linux export macros, `smsendian.h`, and `smscoreapi.h` for message structures and ids. It is intended to be called by transport/core code around message send/receive boundaries.

## Integration Points
Transport drivers and core message processing use these helpers to normalize SMS protocol fields before dispatch and before sending requests. `smscoreapi.c` and `smsdvb-main.c` depend on correctly interpreted message types and lengths. Raw TS/data payloads intentionally bypass word swapping so media payload bytes remain unchanged.

## Risks
Only selected structures are handled explicitly; new message types with mixed-width fields may need custom conversion rather than generic 32-bit word conversion. The transmit helper's naming/conversion direction is easy to misread because it is active only under `__BIG_ENDIAN`. Incorrectly converting raw payload messages would corrupt transport streams or firmware data.

## Test/Build Signals
Build signals include exported symbols resolving for Siano transport users and no warnings on both endian configurations. Runtime signals on big-endian hardware are correct firmware version parsing, successful command responses, uncorrupted TS/data payloads, and no message routing failures caused by unswapped headers.
