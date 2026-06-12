# Research: sources/linux/sound/core/seq/seq_compat.c

Purpose

This file provides 32-bit compatibility handling for selected ALSA sequencer ioctls. It is included from `seq_clientmgr.c` when `CONFIG_COMPAT` is enabled.

Important APIs/Data Structures

- Defines compat layouts such as `struct snd_seq_port_info32` for ioctl structures whose layout differs between 32-bit userspace and native kernel ABI.
- Provides compat translation helpers and a compat ioctl dispatcher used by the sequencer file operations.
- Relies on native ioctl handlers from `seq_clientmgr.c` after translating structures.

Control Flow

The compat ioctl path receives a 32-bit command/pointer, copies a compat structure from userspace when needed, converts it to the native structure, calls the corresponding native sequencer ioctl logic, converts results back, and copies to the compat userspace pointer.

Dependencies

It depends on `<linux/compat.h>` and `<linux/slab.h>`. Because it is textually included in `seq_clientmgr.c`, it also depends on static helper names, ioctl tables, and client-manager context from that file.

Integration Points

`seq_clientmgr.c` includes this file and assigns the compat ioctl file-operation hook when enabled. It preserves 32-bit ABI support for `/dev/snd/seq`.

Risks

Compat structure drift can break 32-bit applications. Textual inclusion means refactors in `seq_clientmgr.c` can silently break compat compilation. Pointer and size translation bugs can leak kernel data or reject valid userspace requests.

Test/Build Signals

Build with `CONFIG_COMPAT=y`. Runtime validation should run 32-bit sequencer ioctl tests for port info and other translated commands and compare behavior with native 64-bit clients.
