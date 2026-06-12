# Research: sources/linux/kernel/up.c

## Purpose

`up.c` provides uniprocessor implementations of SMP helper APIs. It lets code written against SMP call-function interfaces compile and run on single-CPU kernels.

## Important APIs/Data Structures

- `smp_call_function_single()` invokes a callback on CPU 0.
- `smp_call_function_single_async()` invokes a `call_single_data_t` callback.
- `on_each_cpu_cond_mask()` conditionally calls a function for CPU 0 under UP-compatible preemption/IRQ rules.
- `smp_call_on_cpu()` runs a callback on CPU 0 and optionally pins a physical vCPU through the hypervisor API.

## Control Flow

The single-CPU call helpers reject nonzero CPU targets with `-ENXIO`. For CPU 0, they disable local interrupts, call the target function synchronously, and restore interrupts. `on_each_cpu_cond_mask()` disables preemption, checks the optional condition and CPU mask for CPU 0, then invokes the callback with interrupts disabled. `smp_call_on_cpu()` optionally pins the vCPU, calls the function, and unpins afterward.

## Dependencies

The file depends on interrupt control, SMP type definitions, export symbols, preemption behavior, CPU masks, and hypervisor pinning support.

## Integration Points

Generic kernel code can call these exported APIs without special-casing UP builds. Hypervisor-aware callers can use `smp_call_on_cpu()` with `phys=true` to request stable physical CPU execution.

## Risks

These helpers do not queue asynchronous work in UP; they execute immediately. Callers expecting true remote execution or deferred behavior must tolerate synchronous execution. `smp_call_function_single_async()` does not validate the CPU argument in this snapshot, unlike the synchronous variant.

## Test/Build Signals

UP builds should link callers of SMP helper APIs against this file. Runtime checks include nonzero CPU rejection, IRQ state restoration, conditional mask behavior for CPU 0, and hypervisor pin/unpin pairing for physical calls.
