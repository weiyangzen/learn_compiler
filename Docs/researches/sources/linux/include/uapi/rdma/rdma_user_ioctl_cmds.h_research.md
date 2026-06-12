# Research: sources/linux/include/uapi/rdma/rdma_user_ioctl_cmds.h

## Purpose
Defines the generic attribute-array RDMA verbs ioctl wire format. It supplies the ioctl magic, `RDMA_VERBS_IOCTL`, attribute flags, per-attribute representation, and top-level ioctl header.

## Important APIs/Data Structures
- `RDMA_IOCTL_MAGIC` is the ioctl magic and `RDMA_VERBS_IOCTL` encodes the command over `struct ib_uverbs_ioctl_hdr`.
- `UVERBS_ATTR_F_MANDATORY` and `UVERBS_ATTR_F_VALID_OUTPUT` describe attribute requirements and kernel output validity.
- `struct ib_uverbs_attr` carries one command attribute with ID, length, flags, enum data, and a 64-bit data or signed-FD field.
- `struct ib_uverbs_ioctl_hdr` names length, object ID, method ID, attribute count, driver ID, and a flexible array of attributes.

## Control Flow
- User space builds one ioctl header, fills object/method IDs from command headers, appends attributes, and submits `RDMA_VERBS_IOCTL`.
- The kernel validates the header length, dispatches by object/method/driver ID, then parses each attribute according to the method schema.
- Mandatory attributes must be understood; valid-output bits are set by the kernel for output attributes.

## Dependencies
- Includes `<linux/types.h>` and `<linux/ioctl.h>`.

## Integration Points
- This is the transport format used by modern RDMA uverbs ioctl commands.
- `ib_user_ioctl_cmds.h` and provider command headers define the numeric object/method/attribute schemas carried by these structures.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Flexible attribute arrays require precise length accounting to prevent truncation or overread.
- The `driver_id` must match stable IDs from `ib_user_ioctl_verbs.h`; otherwise provider-specific methods can be dispatched incorrectly.

## Test/Build Signals
- Build signal is successful compilation of rdma-core ioctl code.
- Runtime signals are accepted ioctl headers, correct mandatory-attribute rejection on malformed tests, and successful core/provider object operations.

