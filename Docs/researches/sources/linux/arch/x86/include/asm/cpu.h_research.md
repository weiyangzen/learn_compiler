# Research: sources/linux/arch/x86/include/asm/cpu.h

## Purpose
Provides x86-specific interfaces for CPU topology, capability, or lifecycle state. In this header, the interface is expressed through 13 callable helper(s) plus preprocessor constants that let higher layers inline arch-specific behavior.

## Important APIs/Data Structures
Key callable interfaces: `soft_restart_cpu`, `ap_init_aperfmperf`, `mwait_usable`, `handle_user_split_lock`, `handle_guest_split_lock`, `handle_bus_lock`, `split_lock_init`, `bus_lock_init`, `init_ia32_feat_ctl`, `intel_collect_cpu_info`. Important types or enums: `cpuinfo_x86`, `pt_regs`, `cpu_signature`, `cpumask`. Notable macros/constants: `_ASM_X86_CPU_H`, `cpu_physical_id`.

## Control Flow
Most control flow is inlined into callers. The header encodes small fast paths directly in C or inline assembly, so runtime behavior depends on which helper each caller selects and which build-time configuration blocks are active.

## Dependencies
Direct dependencies are `linux/device.h`, `linux/cpu.h`, `linux/topology.h`, `linux/nodemask.h`, `linux/percpu.h`, `asm/ibt.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration happens through inlining or external implementation of the declared helpers. Any x86 code that needs CPU topology, capability, or lifecycle state includes this header and then calls or expands the exported names directly.

## Risks
Because consumers often expand this header in assembly or other low-level contexts, even small mistakes can spread widely and become hard to diagnose.

## Test/Build Signals
Relevant signals are compile-time coupling to 6 include(s), 13 declared or inline API surface(s), 2 macro/constant definition(s), header size of about 70 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
