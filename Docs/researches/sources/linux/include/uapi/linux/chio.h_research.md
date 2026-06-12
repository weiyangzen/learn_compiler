# Research: sources/linux/include/uapi/linux/chio.h

## Purpose
This header defines the ioctl ABI for SCSI media changer devices, covering element addressing, robotic moves, exchanges, position commands, element status, volume tags, and changer capability queries.

## Important APIs/Data Structures
Element types are `CHET_*`. Core ioctl payloads are `struct changer_params`, `struct changer_vendor_params`, `struct changer_move`, `struct changer_exchange`, `struct changer_position`, `struct changer_element_status`, `struct changer_get_element`, and `struct changer_set_voltag`. Ioctls include `CHIOMOVE`, `CHIOEXCHANGE`, `CHIOPOSITION`, `CHIOGPARAMS`, `CHIOGSTATUS`, `CHIOGELEM`, `CHIOINITELEM`, `CHIOSVOLTAG`, and `CHIOGVPARAMS`.

## Control Flow
Userspace queries changer geometry, addresses elements by type/unit, issues movement or exchange operations, and then reads element status or detailed element metadata. Volume tags can be set or cleared by a dedicated ioctl.

## Dependencies
The header depends on ioctl macro definitions from the UAPI environment and uses `__user` annotations for userspace buffers.

## Integration Points
It integrates media changer device nodes, SCSI changer drivers, backup/archival software, and robotic tape or optical libraries.

## Risks
Wrong element type/unit mapping can move media to the wrong slot or drive. `CHIOGSTATUS` uses a userspace data pointer, so structure sizing and buffer length expectations must match the driver. Some picker ioctls are marked not implemented.

## Test/Build Signals
Build signals are ioctl macro availability and userspace compilation. Runtime signals include successful parameter queries, status reads for each element class, controlled move/exchange operations, and expected errors for unsupported picker operations.
