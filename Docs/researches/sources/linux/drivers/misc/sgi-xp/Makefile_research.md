# Research: sources/linux/drivers/misc/sgi-xp/Makefile

## Purpose

This Makefile defines the SGI XP/XPC driver objects built when `CONFIG_SGI_XP` is enabled. It groups the base XP shim, the XPC cross-partition communication module, and the XP network client.

## Important APIs/Data Structures

- `obj-$(CONFIG_SGI_XP) += xp.o` builds the base XP module.
- `xp-y := xp_main.o xp_uv.o` links XP common code with the UV-specific implementation.
- `obj-$(CONFIG_SGI_XP) += xpc.o` builds the XPC communication module.
- `xpc-y := xpc_main.o xpc_channel.o xpc_partition.o xpc_uv.o` links XPC common channel/partition logic with UV-specific operations.
- `obj-$(CONFIG_SGI_XP) += xpnet.o` builds the XP networking consumer.

## Control Flow

Kbuild evaluates `CONFIG_SGI_XP`; when enabled, it compiles the object lists and links multi-object modules according to `*-y` lists. The common objects provide exported APIs and state machines, while `*_uv.o` supplies hardware-specific operation hooks for UV systems.

## Dependencies

The file depends on Linux Kbuild multi-object syntax and the `CONFIG_SGI_XP` configuration symbol. It references `xpc_uv.o` and `xpnet.o`, which are outside this work item but part of the same build target.

## Integration Points

The object grouping determines which implementation files satisfy symbols declared in `xp.h` and `xpc.h`. `xp_main.o` exports the XP interface, `xpc_main.o` registers XPC callbacks through XP, and UV files bind those abstractions to platform and GRU services.

## Risks

Any mismatch between listed objects and exported prototypes will surface as link failures. Since both `xp.o` and `xpc.o` are gated by the same config symbol, partial builds of only the base API or only XPC are not represented here. Code outside this work item, especially `xpc_uv.o` and `xpnet.o`, can affect final link and runtime behavior.

## Test/Build Signals

The primary signal is a successful kernel/module build with `CONFIG_SGI_XP=y` or `m`. Link success confirms that UV hooks, XP exports, and XPC arch operation references are resolved across the listed objects.
