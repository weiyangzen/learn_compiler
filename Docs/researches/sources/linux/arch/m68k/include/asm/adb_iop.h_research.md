# Research: sources/linux/arch/m68k/include/asm/adb_iop.h

## Purpose
This header defines the Apple Desktop Bus over IOP message format and command constants used on m68k Macintosh systems that tunnel ADB through an I/O processor channel.

## Important APIs/Data Structures
Key constants are `ADB_IOP`, `ADB_CHAN`, the command flags such as `ADB_IOP_LISTEN`, `ADB_IOP_TALK`, `ADB_IOP_RESET`, and message-state bits like `ADB_IOP_EXPLICIT`, `ADB_IOP_AUTOPOLL`, `ADB_IOP_SRQ`, and `ADB_IOP_TIMEOUT`. The central data structure is `struct adb_iopmsg`, which carries flags, byte count, command byte, eight bytes of ADB payload, and spare storage.

## Control Flow
The header contains no functions. Consumers construct `struct adb_iopmsg`, set command and flag bits, send it through the IOP transport, and then interpret returned flags to decide whether the exchange succeeded, timed out, or signaled service requests.

## Dependencies
It depends on the IOP numbering namespace through `IOP_NUM_ISM` and standard fixed-width kernel integer types such as `__u8`.

## Integration Points
It is consumed by Macintosh ADB and IOP support code, especially where ADB traffic must be wrapped into IOP channel messages instead of directly bit-banged or accessed through another controller.

## Risks
The message format is compact and hardware-specific, so any disagreement between sender and receiver about flag semantics or payload length can corrupt command handling. The comment about uncertain A/UX header significance also hints at historical rather than strongly validated documentation.

## Test/Build Signals
Build validation comes from successful compilation of Mac ADB/IOP code. Runtime validation would be correct keyboard/mouse ADB operation, command completion, and expected timeout or autopoll behavior.
