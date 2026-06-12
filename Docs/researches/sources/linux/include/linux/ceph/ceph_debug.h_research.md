# Research: sources/linux/include/linux/ceph/ceph_debug.h

## Purpose
Defines Ceph-specific debug and client-prefixed logging macros on top of kernel printk/pr_debug facilities.

## Important APIs/Data Structures
Macros include `dout()`, `doutc()`, and client-prefixed notice/info/warn/error variants, including once and ratelimited forms. `pr_fmt` prefixes messages with `KBUILD_MODNAME`.

## Control Flow
With `CONFIG_CEPH_LIB_PRETTYDEBUG`, debug logs can include basename and line number when debug is active; otherwise debug macros compile to `no_printk()` for format checking. Without pretty debug, macros wrap plain `pr_debug()` with Ceph client context.

## Dependencies
Includes `linux/string.h` for `kbasename()` in pretty debug mode and relies on printk infrastructure from surrounding includes.

## Integration Points
Used throughout Ceph client code to produce module- and client-contextual logs including fsid and global ID.

## Risks
Client logging macros assume the `client` expression exposes `fsid` and `monc.auth->global_id`. Debug-only arguments still need to be type-correct due to `no_printk()` checking.

## Test/Build Signals
Builds with pretty debug, dynamic debug, and non-debug configs validate macro forms. Runtime signals are correctly prefixed Ceph logs and ratelimited behavior.
