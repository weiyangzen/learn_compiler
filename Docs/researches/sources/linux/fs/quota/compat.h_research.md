# Research: sources/linux/fs/quota/compat.h

## Purpose
`compat.h` defines 32-bit compatibility layouts for quota ioctls/stat structures used when compat userspace interacts with quota interfaces.

## Important APIs/Data Structures
It defines `struct compat_if_dqblk`, `struct compat_fs_qfilestat`, and `struct compat_fs_quota_stat`. The fields use compat-sized integer types such as `compat_u64`, `compat_uint_t`, and `compat_int_t`, plus fixed signed/unsigned narrow fields.

## Control Flow
The header has no runtime control flow. It provides data layout declarations consumed by quota compat handling code outside this listed subset.

## Dependencies
It includes `linux/compat.h` for compat integer typedefs. The structure names mirror quota data exchanged with userspace, preserving field order and compat widths.

## Integration Points
The definitions integrate with quota control paths that need to translate between native kernel quota structures and compat userspace ABI structures.

## Risks
ABI layout is the primary risk: field type, order, or padding changes would break compat ioctl interpretation. The signedness and width of time limits, warning limits, and quota counters must remain stable.

## Test/Build Signals
Build signals include successful compilation of quota compat code against these declarations. Runtime signals would be correct quota stat/block responses for 32-bit userspace on a 64-bit kernel.
