# Research: sources/linux/init/noinitramfs.c

## Purpose
`noinitramfs.c` creates a minimal default rootfs when no initramfs population path is built or used. It ensures early userspace has `/dev`, `/dev/console`, and `/root`.

## Important APIs/Data Structures
The only function is `default_rootfs()`, registered with `rootfs_initcall(default_rootfs)`. It uses `init_mkdir()`, `init_mknod()`, `new_encode_dev(MKDEV(5, 1))`, and mode bits for a character console device.

## Control Flow
At rootfs initcall time, `default_rootfs()` enables usermode helpers, creates `/dev`, creates `/dev/console` as major 5 minor 1 with owner read/write permissions, then creates `/root` with mode `0700`. Any failure jumps to a warning path and returns the error.

## Dependencies
The file depends on init syscall wrappers, device number encoding, stat mode definitions, and usermode helper infrastructure.

## Integration Points
It provides the fallback rootfs shape expected later by `console_on_rootfs()` in `main.c`, which attempts to open `/dev/console` for stdin/stdout/stderr.

## Risks
The fallback is intentionally minimal; it does not provide an init binary or full device tree. Failure to create `/dev/console` can leave the later console open path without an initial console. Because it runs as a rootfs initcall, ordering relative to other rootfs setup must remain clear.

## Test/Build Signals
Boot logs emit `Failed to create a rootfs` on error. Successful later opening of `/dev/console` is the practical integration signal.
