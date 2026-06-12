# Research: sources/linux/sound/soc/sof/xtensa/core.c

## Purpose
This file implements Xtensa-specific SOF DSP crash reporting. It decodes exception causes, prints Xtensa oops registers, and dumps stack and AR registers.

## Important APIs/Data Structures
`struct xtensa_exception_cause` maps Xtensa exception IDs to names and descriptions. `xtensa_dsp_oops` consumes `struct sof_ipc_dsp_oops_xtensa`. `xtensa_stack` dumps stack words and optional AR registers. The exported `sof_xtensa_arch_ops` provides `.dsp_oops` and `.dsp_stack`.

## Control Flow
On firmware exception, SOF core calls the architecture ops. `xtensa_dsp_oops` searches the exception table and prints core exception registers. `xtensa_stack` prints stack words in groups of four and, if present, prints AR register blocks.

## Dependencies
It depends on SOF Xtensa IPC definitions, SOF private arch-op declarations, `hex_dump_to_buffer`, and kernel device logging.

## Integration Points
SOF core debug paths use `sof_xtensa_arch_ops` through DSP architecture ops to make firmware crashes actionable on Xtensa DSP platforms.

## Risks
Exception cause descriptions are static and may lag newer Xtensa variants. Stack dumping assumes stack word count and AR count are sane and provided by firmware crash records.

## Test/Build Signals
Build signal is export namespace `SND_SOC_SOF_XTENSA`. Runtime validation is readable firmware oops logs with exception cause, EPC/EPS registers, stack dump, and AR registers when firmware supplies them.
