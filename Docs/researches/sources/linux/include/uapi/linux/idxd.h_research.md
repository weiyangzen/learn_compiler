# Research: sources/linux/include/uapi/linux/idxd.h

## Purpose
This header defines user ABI descriptors and completion records for Intel DSA/IAA accelerator devices managed by the idxd driver. It provides operation flags, submit-command statuses, opcodes, completion statuses, hardware descriptor layouts, and raw descriptor forms.

## Important APIs and Data Structures
`enum idxd_scmd_stat` reports command status. `IDXD_OP_FLAG_*` bits control descriptor behavior such as completion, fencing, cache control, status writes, and CRC options. `enum dsa_opcode`, `iax_opcode`, `dsa_completion_status`, and `iax_completion_status` define work types and outcomes. `struct dsa_hw_desc`, `iax_hw_desc`, `dsa_completion_record`, `iax_completion_record`, and raw variants define device-facing layouts.

## Control Flow
User space fills a hardware descriptor with opcode, flags, addresses, sizes, and completion-record pointer, submits it through the device work-queue mechanism, then inspects the completion record status and result fields.

## Dependencies
It includes `<linux/types.h>`.

## Integration Points
It integrates with idxd character-device or mmap work-queue interfaces and accelerator libraries that offload memory, CRC, compare, fill, delta, decompression, and analytics operations.

## Risks
Descriptor layout is hardware ABI. Invalid flags, addresses, completion pointers, or opcode-specific fields can produce device faults or partial work. Completion status must be masked with `DSA_COMP_STATUS_MASK` where appropriate.

## Test and Build Signals
Build signals include accelerator user libraries compiling. Runtime signals include successful descriptor submission, completion records transitioning to success or expected error codes, and correct behavior for representative DSA and IAX opcodes.
