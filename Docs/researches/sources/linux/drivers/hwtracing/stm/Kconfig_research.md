# Research: sources/linux/drivers/hwtracing/stm/Kconfig

## Purpose
This Kconfig file defines the System Trace Module framework and optional STM protocol/source/test drivers. It describes STM as an STP-format trace device class and exposes protocol choices and sample trace sources.

## Important APIs/data structures
Symbols are `CONFIG_STM`, `CONFIG_STM_PROTO_BASIC`, `CONFIG_STM_PROTO_SYS_T`, `CONFIG_STM_DUMMY`, `CONFIG_STM_SOURCE_CONSOLE`, `CONFIG_STM_SOURCE_HEARTBEAT`, and `CONFIG_STM_SOURCE_FTRACE`.

## Control flow
There is no runtime control flow. Configuration choices determine which objects the Makefile builds and which modules may register STM protocols, devices, or sources.

## Dependencies
`CONFIG_STM` selects `CONFIGFS_FS`. `CONFIG_STM_SOURCE_FTRACE` depends on `TRACING`. The protocol options default to `STM`.

## Integration points
The local Makefile consumes these symbols. `core.c` and `policy.c` implement the framework behind `CONFIG_STM`. Protocol and source modules register through STM APIs when their symbols are enabled.

## Risks
Disabling the basic protocol can affect compatibility, although the core attempts to request `stm_p_basic` when it is enabled. SyS-T requires compatible decoding on the receiver side. Source modules require an STM policy and link to become useful.

## Test/build signals
Build matrix should cover `STM=y/m`, both protocols, dummy device, and each source option. Runtime signals include STM and stm_source classes and the configfs `stp-policy` subsystem.
