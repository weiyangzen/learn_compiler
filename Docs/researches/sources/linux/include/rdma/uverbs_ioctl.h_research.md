# Research: sources/linux/include/rdma/uverbs_ioctl.h

## Purpose
`uverbs_ioctl.h` defines the RDMA userspace verbs ioctl schema language, compressed UAPI radix keys, parser result structures, copy helpers, object access helpers, and compatibility helpers for driver `ib_udata`.

## Important APIs/Data Structures
`enum uverbs_attr_type` identifies parser attribute kinds: pointer input/output, IDR object, FD object, raw FD, enum input, and IDR arrays. `enum uverbs_obj_access` describes object access mode: read, write, new, or destroy. `struct uverbs_attr_spec`, `uverbs_attr_def`, `uverbs_method_def`, `uverbs_object_def`, and `uapi_definition` form the static method/object description language.

Radix key helpers include `uapi_key_obj()`, `uapi_key_ioctl_method()`, `uapi_key_write_method()`, `uapi_key_write_ex_method()`, `uapi_key_attr()`, `uapi_bkey_attr()`, and predicate helpers for object/method/attribute keys. Declaration macros include `DECLARE_UVERBS_OBJECT`, `DECLARE_UVERBS_WRITE`, `DECLARE_UVERBS_WRITE_EX`, `UAPI_DEF_*`, and attribute builder macros such as `UVERBS_ATTR_IDR`, `UVERBS_ATTR_PTR_IN`, `UVERBS_ATTR_ENUM_IN`, `UVERBS_ATTR_FLAGS_IN`, and `UVERBS_ATTR_UHW`.

Parser output structures are `uverbs_ptr_attr`, `uverbs_obj_attr`, `uverbs_objs_arr_attr`, `uverbs_attr`, and `uverbs_attr_bundle`. Helper APIs retrieve attributes, objects, enum IDs, lengths, arrays, inline/allocated pointers, and copy data to/from userspace.

## Control Flow
Static UAPI definitions are compiled into object/method/attribute trees and compressed into radix keys. During an ioctl, the parser validates mandatory attributes, lengths, zero extension rules, object access modes, enum selections, and driver UHW data. The handler receives a `uverbs_attr_bundle`; it pulls typed attributes with helpers, copies input, gets objects, emits output, and finalizes newly created uobjects.

Legacy write-style uverbs paths are modeled as special method keys so the same framework can describe write, write_ex, and ioctl methods. Compatibility helpers validate `ib_udata` input structures by minimum size and zero trailing data, and respond by truncating or zero-padding output.

## Dependencies
This header depends on `uverbs_types.h`, Linux user access helpers, RDMA user ioctl UAPI headers, and IB user command headers. It is conditional on `CONFIG_INFINIBAND_USER_ACCESS`; without that config, userspace copy/allocation helpers return `-EINVAL`.

## Integration Points
Drivers and RDMA core method tables include this header to define new uverbs objects and methods. Handler code uses `rdma_udata_to_drv_context()`, `rdma_udata_to_dev()`, object lookup helpers, and copy helpers to bridge parsed userspace data to driver operations. UHW attributes preserve legacy driver-specific payloads.

## Risks
This is a boundary-facing header, so length validation, zero-trailing compatibility, object access mode, and copy-to/from-user behavior are security critical. Incorrect radix key construction can make methods unreachable or collide. Using `_uverbs_copy_from()` with extensible/min-size attributes can reject valid userspace layouts; using the zeroing variant incorrectly can hide missing fields.

## Test/Build Signals
Build signals include compile-time `BUILD_BUG_ON_ZERO` checks in macros and successful construction of object/method tables. Runtime signals include parser acceptance/rejection tests, optional/mandatory attribute behavior, object create/destroy finalization, flags/const bounds checks, UHW pass-through, and compatibility tests with shorter/longer userspace structs.
