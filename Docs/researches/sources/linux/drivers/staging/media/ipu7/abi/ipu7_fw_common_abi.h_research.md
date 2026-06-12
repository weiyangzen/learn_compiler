# Research: sources/linux/drivers/staging/media/ipu7/abi/ipu7_fw_common_abi.h

## Purpose
This header defines common packed ABI primitives used by IPU7 firmware messages: device address type, version lists, TLV headers/lists, message errors, generic message headers, indirect messages, logs, and common queue IDs.

## Important APIs/Data Structures
- `ia_gofo_addr_t` is the firmware-visible 32-bit address type.
- `struct ia_gofo_version_s` and `struct ia_gofo_msg_version_list` encode supported messaging versions.
- `struct ia_gofo_tlv_header` and `struct ia_gofo_tlv_list` define extensible packed message containers.
- `struct ia_gofo_msg_err` and related enums define error groups and general error codes.
- `struct ia_gofo_msg_header`, `_ack`, `ia_gofo_msg_indirect`, and log structures define reusable message envelopes.
- Queue IDs reserve ACK, LOG, and device input queues.

## Control Flow
No runtime flow exists in this header. Other code embeds these structures into boot, ISYS, and PSYS messages and checks `IA_GOFO_MSG_ERR_IS_OK()` on firmware acknowledgements.

## Dependencies
It includes `<linux/types.h>` and relies on packed layout pragmas. Other ABI headers include this as the common foundation.

## Integration Points
It is included by boot, syscom, ISYS, and PSYS messaging headers. The syscom and firmware command code pass these packed structures through DMA-backed queues.

## Risks
The include guard contains a spelling typo (`COMMOM`) but is internally consistent. ABI risks dominate: changing packing, address width, TLV alignment, or queue IDs breaks firmware compatibility.

## Test/Build Signals
Build coverage validates type availability. Runtime signals include firmware accepting version lists and correctly parsing TLV, indirect, log, and error messages.
