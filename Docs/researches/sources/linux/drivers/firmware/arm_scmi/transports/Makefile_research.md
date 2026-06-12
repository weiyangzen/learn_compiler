# Research: sources/linux/drivers/firmware/arm_scmi/transports/Makefile

## Purpose
This Makefile maps SCMI transport Kconfig symbols to transport module objects and applies one compiler workaround for SMC on Thumb2 Clang profiling builds.

## Important APIs/Data Structures
`scmi_transport_smc-objs`, `scmi_transport_mailbox-objs`, `scmi_transport_optee-objs`, and `scmi_transport_virtio-objs` map each module wrapper to its single C source.

`obj-$(CONFIG_...)` lines include objects according to selected Kconfig symbols.

`CFLAGS_REMOVE_smc.o += $(CC_FLAGS_FTRACE)` removes ftrace profiling flags from SMC under a specific Thumb2/Clang combination.

## Control Flow
Kbuild evaluates selected config symbols and emits the matching transport objects. The SMC object is listed before mailbox so compatible matching precedence favors SMC where both could match.

## Dependencies
The file depends on Kbuild variables from the kernel build system and transport Kconfig symbols.

## Integration Points
It is the build glue between `transports/Kconfig` and transport implementations. The comment about SMC precedence matters for device-tree compatible matching order.

## Risks
Changing object order can affect probe precedence for overlapping compatibles. Removing the SMC ftrace workaround can break builds where SMCCC uses R7 while Clang also wants R7 as a frame pointer in Thumb2 profiling mode.

## Test/Build Signals
Run kernel builds with each transport symbol selected. Specifically test `CONFIG_THUMB2_KERNEL=y`, `CONFIG_CC_IS_CLANG=y`, and tracing/profiling flags to confirm `smc.o` compiles without R7 conflicts.
