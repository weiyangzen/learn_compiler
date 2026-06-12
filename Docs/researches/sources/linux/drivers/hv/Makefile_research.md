# Research: sources/linux/drivers/hv/Makefile

## Purpose
This Makefile maps Hyper-V configuration symbols to VMBus, utilities, balloon, root partition, VTL, and common Hyper-V build objects.

## Important APIs/Data Structures
- `hv_vmbus-y` includes `vmbus_drv.o`, `hv.o`, `connection.o`, `channel.o`, `channel_mgmt.o`, `ring_buffer.o`, and `hv_trace.o`.
- `hv_utils-y` includes utility, KVP, snapshot, and utility transport objects.
- `mshv_root-y` and `mshv_vtl-y` define root partition and VTL driver object groups.
- `obj-$(CONFIG_HYPERV) += hv_common.o` and `obj-$(subst m,y,$(CONFIG_MSHV_ROOT)) += hv_proc.o` force common/proc code into built-in form as needed.
- Trace/balloon objects add `-I$(src)` include flags.

## Control Flow
- If `CONFIG_HYPERV_VMBUS` is enabled, Kbuild links the VMBus composite object, including `channel.c`.
- Utility, balloon, root, and VTL symbols independently add their composite objects.
- Optional debugfs and tracepoint support add root debug or trace objects.
- If either root or VTL support is configured, `mshv_common.o` is built in.

## Dependencies
- Consumes symbols from `drivers/hv/Kconfig`.
- The VMBus object list assumes tight coupling between connection management, channel management, channel ring I/O, and ring-buffer implementation.
- Root/VTL objects depend on the MSHV headers and common code in this directory.

## Integration Points
- Places `channel.c` inside the `hv_vmbus` module/built-in unit, where it shares internals with `hyperv_vmbus.h`, connection state, and ring buffer helpers.
- Ensures `hv_common.o` is built when base Hyper-V support is enabled, even without modular VMBus.
- Keeps root and VTL support separate while sharing `mshv_common.o` when either is present.

## Risks
- Moving `channel.o` out of `hv_vmbus-y` would break access to VMBus internal symbols and exported channel APIs used by client drivers.
- Built-in forcing for `hv_proc.o` and `mshv_common.o` means module/built-in expectations are not purely the tristate values.
- Include path flags are object-specific; new trace users may need similar CFLAGS.

## Test/Build Signals
- `CONFIG_HYPERV_VMBUS=m/y` must compile and link `channel.o` with ring buffer and connection objects.
- `CONFIG_HYPERV_TESTING` adds `hv_debugfs.o`.
- `CONFIG_TRACEPOINTS` adds `mshv_trace.o` for root support.
