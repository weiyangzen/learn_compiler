# Research: sources/linux/arch/powerpc/platforms/powernv/opal-wrappers.S

## Purpose
`opal-wrappers.S` contains the low-level assembly trampoline used to enter OPAL firmware from the Linux kernel and return safely with the expected MSR/TB/TOC context.

## Important APIs/Data Structures
- `_GLOBAL_TOC(__opal_call)`: callable assembly entry used by higher-level C OPAL wrapper macros.
- Stack parameters:
- `STK_PARAM(R11)` carries the OPAL token/opcode.
- `STK_PARAM(R12)` carries the MSR value to restore on return.
- HSRR0/HSRR1 are loaded with the OPAL entry address and return-state MSR before `hrfid`.

## Control Flow
- Save LR, strip IR/DR/LE bits from the saved MSR, program `opal_return` as the return address, load the OPAL base/entry pair, move the entry to `HSRR0`, move the prepared MSR to `HSRR1`, load the opcode into `r0`, and `hrfid` into firmware.
- On return, restore the original MSR.
- Big-endian kernels can use `mtmsrd` directly.
- Little-endian kernels must switch endianness via an `hrfid` sequence with byte-reversed MSR load.
- Finally restore TOC, LR, and return with `blr`.

## Dependencies
- PowerPC assembly support headers, hypervisor-call conventions, and the global `opal` descriptor populated from early DT parsing.

## Integration Points
- This is the architectural foundation beneath all C-level OPAL firmware calls.
- The tracepoint logic in `opal-tracepoints.c` and the C helpers in `opal.c` depend on this ABI being correct.

## Risks
- Any mistake here breaks every OPAL call path.
- Endianness restoration is especially delicate on little-endian kernels because it cannot be done with a simple register write.
- The code assumes the `opal` descriptor points to valid firmware entry state discovered during early boot.

## Test/Build Signals
- There is no independent runtime registration; correctness is inferred from all OPAL calls working.
- Build-time coupling to `asm-offsets.h`, `hvcall.h`, and PowerPC firmware conventions is strict.
