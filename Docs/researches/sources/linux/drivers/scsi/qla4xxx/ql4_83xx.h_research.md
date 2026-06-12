# Research: sources/linux/drivers/scsi/qla4xxx/ql4_83xx.h

## Purpose
This header defines ISP83xx/8042 register addresses, flash/reset constants, IDC control bits, reset-template opcodes, reset-template structures, and minidump entry formats used by `ql4_83xx.c` and shared qla4xxx 8xxx code.

## Important APIs/data structures
Important constants include flash lock/control registers, driver lock registers, IDC version/control registers, CRB device and driver state registers, firmware version/image registers, mailbox interrupt registers, flash command/status values, reset template offsets, and reset opcodes. Core structures are `qla4_83xx_reset_template_hdr`, `qla4_83xx_reset_entry_hdr`, `qla4_83xx_poll`, `qla4_83xx_rmw`, `qla4_83xx_entry`, `qla4_83xx_quad_entry`, `qla4_83xx_reset_template`, multiple minidump entries, `qla4_83xx_idc_information`, and PEX DMA descriptor formats.

## Control flow
There is no executable control flow. The constants guide direct/indirect register access, flash reads, IDC ownership, reset-template interpretation, minidump capture, and pause-frame control. Reset entry opcodes select the handler used by `qla4_83xx_process_reset_template()`.

## Dependencies
The file depends on Linux endian types and on `struct qla8xxx_minidump_entry_hdr` from included qla4xxx 8xxx headers. Its values are tightly coupled to ISP83xx firmware, flash layout, and hardware register maps.

## Integration points
`ql4_83xx.c` consumes almost every reset, flash, lock, and register constant. `ql4_def.h` embeds `qla4_83xx_reset_template` and `qla4_83xx_idc_information` inside `scsi_qla_host`. Minidump structures integrate with qla4xxx firmware dump parsing for ISP83xx/8042 devices.

## Risks
These definitions are hardware ABI. Incorrect addresses, bit values, opcode sizes, or packing can wedge reset recovery, corrupt flash reads, or produce invalid minidumps. Reset-template offsets and sizes are read from flash, so structure layout must remain exact.

## Test/build signals
Build signals include successful compilation of `ql4_83xx.c` and shared minidump code. Runtime signals include valid reset template signature/checksum, successful IDC parameter reads, working flash direct-window reads, reset sequence completion, and valid minidump entries for ISP83xx/8042 hardware.
