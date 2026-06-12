# Research: sources/linux/arch/s390/include/asm/uv.h

## Purpose

Defines the Ultravisor command IDs, control blocks, feature bits, and call wrappers used by protected-virtualization support on s390.

## Important APIs/Data Structures

- Primary data structures: `struct uv_cb_header`, `struct uv_cb_qui`, `struct uv_key_hash`, `struct uv_cb_query_keys`, `struct uv_cb_init`, `struct uv_cb_cgc`, ....
- Enumerations: `enum uv_cmds_inst`, `enum uv_feat_ind`, `enum uv_secret_types`.
- Key macros/constants: `_ASM_S390_UV_H`, `UVC_CC_OK`, `UVC_CC_ERROR`, `UVC_CC_BUSY`, `UVC_CC_PARTIAL`, `UVC_RC_EXECUTED`, `UVC_RC_INV_CMD`, `UVC_RC_INV_STATE`, ....
- Callable helpers or declarations: `uv_retrieve_secret`, `uv_pin_shared`, `uv_destroy_folio`, `uv_destroy_pte`, `uv_convert_from_secure_pte`, `s390_wiggle_split_folio`, ....
- Direct dependencies pulled into the interface: `<linux/types.h>`, `<linux/errno.h>`, `<linux/bug.h>`, `<linux/sched.h>`, `<asm/page.h>`, `<asm/asm.h>`.

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It directly depends on `<linux/types.h>`, `<linux/errno.h>`, `<linux/bug.h>`, `<linux/sched.h>`, `<asm/page.h>`, `<asm/asm.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. The header also depends on the compiler accepting the embedded s390 inline-assembly constraints and on surrounding asm helper macros remaining consistent.

## Integration Points

The interface connects virtualization layers: protected-virtualization, guest/host communication, and KVM userspace control paths all depend on these definitions to agree on command IDs, control-block sizes, and event semantics.

## Risks

Packed structs and bitfields make layout drift a primary risk; even small source edits can silently change hardware-visible or ABI-visible offsets. Inline assembly introduces register-constraint, fault-restart, and facility-detection risks that are hard to catch without architecture-specific testing.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. Extern declarations imply that link-time failures or missing definitions in the owning subsystem are useful secondary signals. Assembler acceptance of the embedded instruction sequences is also a direct build-time signal for this header. The source itself is 641 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
