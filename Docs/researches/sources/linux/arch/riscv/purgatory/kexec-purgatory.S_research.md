# Research: sources/linux/arch/riscv/purgatory/kexec-purgatory.S

## Purpose
This file embeds the linked purgatory binary into a normal object file so the main kernel can link it as data.

## Important APIs/Data Structures
It defines two global symbols in `.rodata`: `kexec_purgatory`, which starts the included binary blob, and `kexec_purgatory_size`, which stores its size in bytes.

## Control Flow
There is no runtime logic beyond data layout. The file uses `.incbin "arch/riscv/purgatory/purgatory.ro"` and computes the size as the difference between the start label and `.Lkexec_purgatory_end`.

## Dependencies
It depends on `purgatory.ro` being produced by the purgatory Makefile.

## Integration Points
This object is how the architecture kexec code gets a relocatable copy of the purgatory payload and its size.

## Risks
The main risk is build-order or path correctness. If the included binary is stale or missing, the architecture kexec payload will be wrong even though this assembly file itself is simple.

## Test/Build Signals
Successful assembly requires `arch/riscv/purgatory/purgatory.ro` to exist. The exported size symbol is the immediate integration signal for downstream consumers.
