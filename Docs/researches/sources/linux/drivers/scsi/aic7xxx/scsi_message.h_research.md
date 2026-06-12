# Research: sources/linux/drivers/scsi/aic7xxx/scsi_message.h

## Purpose
This header defines SCSI message byte constants used by aic7xxx negotiation and message-handling code. It covers one-byte messages, queue tag messages, IDENTIFY message helpers, and extended SDTR/WDTR/PPR negotiation field values.

## Important APIs/data structures
The file exposes constants for messages such as save data pointer, restore pointers, disconnect, message reject, no-op, simple queue tag, and ignore wide residue. `MSG_IDENTIFY(lun, disc)`, `MSG_ISIDENTIFY(m)`, and `MSG_IDENTIFY_LUNMASK` encode and inspect IDENTIFY messages. Extended-message constants cover SDTR length, WDTR bus widths, PPR length, and PPR option bits such as protocol option, RTI, read streaming, QAS, DT, and IU request.

## Control flow
There is no runtime control flow. The IDENTIFY helpers are pure preprocessor expressions used by message construction and classification code.

## Dependencies
The header is self-contained and public-domain. It assumes consumers use SCSI message byte values in protocol contexts where the message length and extended-message opcodes are handled elsewhere.

## Integration points
Aic7xxx SCSI negotiation code can include this file to encode identify messages, check whether an incoming byte is identify-class, build wide/synchronous/parallel protocol request messages, and test negotiated PPR option bits. The constants align with SPI/SCSI wire protocol values rather than Linux-internal enums.

## Risks
`MSG_IDENTIFY(lun, disc)` does not mask `lun`, so callers should ensure the LUN is already within `MSG_IDENTIFY_LUNMASK`. Deprecated 32-bit WDTR bus width is still defined for compatibility, but modern code should not negotiate it unless hardware/protocol context allows. The header defines lengths but not full message packet validation.

## Test/build signals
Build signals are simple inclusion by SCSI message-handling code. Tests should validate IDENTIFY encoding with and without disconnect privilege, identify detection, LUN masking expectations, and PPR option-bit composition for known negotiation examples.
