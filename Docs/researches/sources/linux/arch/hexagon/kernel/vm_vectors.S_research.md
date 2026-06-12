# Research: sources/linux/arch/hexagon/kernel/vm_vectors.S

## Purpose
This file defines the Hexagon VM vector entry stubs that connect hardware or VM exception vectors to the main entry code. It provides the minimal vector-page content needed before higher-level handlers run.

## Important APIs/Data Structures
Important symbols are `_K_provisional_vec` and `_K_VM_event_vector`. The file includes `asm/hexagon_vm.h` so the vector code can use architecture VM definitions while building the stubs.

## Control Flow
The vectors are small fixed branches or setup sequences that forward control into the main entry path once an event arrives. The file’s role is to ensure the processor has valid vector targets before the richer entry assembly takes over.

## Dependencies
It depends on the Hexagon VM ABI and on the entry labels exported elsewhere in the architecture boot and trap code. Because vector placement is architecture-defined, linker placement also matters.

## Integration Points
`vm_entry.S` is the natural downstream consumer because vector stubs ultimately transfer control there or to equivalent entry labels. Early boot code and linker script layout ensure these symbols land where the VM expects vector code to live.

## Risks
Vector mistakes are fatal because the CPU can trap into unmapped or incorrect code before diagnostics exist. Since the file is tiny, failures are usually total rather than partial.

## Test/Build Signals
Assembly and final image linking are the build signals. Runtime validation is implicit in whether interrupts and exceptions can enter the kernel at all.
