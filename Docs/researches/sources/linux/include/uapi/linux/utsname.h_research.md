# Research: sources/linux/include/uapi/linux/utsname.h

## Purpose
`utsname.h` defines legacy and current userspace ABI structures for kernel identity strings returned by uname-style interfaces. It captures multiple historical buffer lengths so old binaries can continue to receive a layout they understand.

## Important APIs/Data Structures
The header defines `__OLD_UTS_LEN` as 8 and `__NEW_UTS_LEN` as 64. `struct oldold_utsname` provides five 9-byte fields: `sysname`, `nodename`, `release`, `version`, and `machine`. `struct old_utsname` expands those five fields to 65 bytes each. `struct new_utsname` keeps 65-byte fields and adds `domainname`.

## Control Flow
The file has no executable control flow. Runtime selection happens in syscall or compatibility code that chooses which structure layout to copy to userspace based on the interface being served.

## Dependencies
There are no preprocessor include dependencies in this header. The ABI relies only on fixed character arrays and the exported length macros.

## Integration Points
The structures integrate with uname-related syscalls, libc compatibility wrappers, and tooling that inspects kernel release or machine identity. The `domainname` field in `new_utsname` is part of the modern layout and must not be projected back into the two older forms.

## Risks
The risk is silent truncation and layout confusion. The old layouts use much shorter fields, while the modern layout has six fields. Any compiler model, binding generator, or compatibility layer must preserve each structure separately and avoid collapsing them into a single logical uname object.

## Test/Build Signals
Useful checks include compiling UAPI consumers, verifying `sizeof` and field offsets for all three structures, and exercising uname compatibility paths that copy data into old and new buffers without overrunning the fixed arrays.
