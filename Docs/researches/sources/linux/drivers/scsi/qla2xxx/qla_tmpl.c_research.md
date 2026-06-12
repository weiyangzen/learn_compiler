# Research: sources/linux/drivers/scsi/qla2xxx/qla_tmpl.c

## Purpose
This file interprets qla27xx firmware dump templates and captures firmware, queue, RAM, register, PCI config, trace, and host-buffer data into qla2xxx firmware dump buffers. It provides the execution engine used by normal firmware dumps and MPI firmware dumps.

## Important APIs/data structures
Public functions are `qla27xx_fwdt_calculate_dump_size()`, `qla27xx_fwdt_template_size()`, `qla27xx_fwdt_template_valid()`, `qla27xx_mpi_fwdump()`, and `qla27xx_fwdump()`. The main dispatch table maps template entry types from `qla_tmpl.h` to handlers such as `qla27xx_fwdt_entry_t262()` for RAM, `t263()` for queues, `t264()` for FCE trace, `t268()` for host buffers, `t273()` for PCI config, and `t276()` for conditional entries.

## Control flow
Validation first checks template type and checksum. Size calculation walks the template with `buf == NULL`, so handlers only account for the bytes they would capture. Dump execution copies the template into the dump buffer, stamps driver/firmware metadata, and walks entries with real capture enabled. Each entry handler emits data, mutates entry metadata when needed, skips unsupported entries by setting `DRIVER_FLAG_SKIP_ENTRY`, and returns the next entry. Fatal capture failures return `INVALID_ENTRY`, zeroing the dump length.

## Dependencies
The implementation depends on `qla_def.h`, `qla_tmpl.h`, qla2xxx register accessors, mailbox dump helpers, PCI config access, target-mode state from `QLA_TGT_MODE_ENABLED()`, firmware trace buffers in `qla_hw_data`, and qla logging/event helpers. It assumes the caller observes hardware-lock rules, especially for `qla27xx_fwdump()`.

## Integration points
`qla27xx_fwdump()` stores the primary firmware dump in `ha->fw_dump`, marks `fw_dumped`, records `fw_dump_len`, and posts `QLA_UEVENT_CODE_FW_DUMP`. `qla27xx_mpi_fwdump()` performs the same role for `ha->mpi_fw_dump`, using the second `fwdt` template and handling repeat dumps through a temporary spare area. Queue capture integrates with request, response, and target ATIO rings.

## Risks
Template parsing is pointer arithmetic over firmware-provided sizes and offsets. Bad sizes, wrong endian handling, or missing end entries can corrupt capture output or walk unexpected memory. Hardware register writes happen only during real capture, so size-only walks must stay side-effect free. RAM range selection relies on firmware memory-size fields being initialized. Conditional entries can skip the following entry and reduce residual counts, which is easy to break.

## Test/build signals
Useful signals include successful qla2xxx build, valid dump templates passing checksum, nonzero dump lengths matching precomputed `fwdt->dump_size`, firmware dump uevents after error capture, and no `Unable to capture FW dump`, `missing end entry`, or unexpected residual messages during dump testing.
