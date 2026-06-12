# Research: sources/linux/arch/x86/include/asm/pc-conf-reg.h

## Purpose
Abstracts the paired 0x22/0x23 PC configuration-register ports that x86 firmware, Cyrix CPUs, and older chipsets use for indexed control access.

## Important APIs/Data Structures
- `PC_CONF_INDEX`, `PC_CONF_DATA`, and `PC_CONF_MPS_IMCR` name the hardware ports/register commonly used for IMCR and related configuration access.
- `pc_conf_get()` writes the target register number to port `0x22` and reads the value back from `0x23`.
- `pc_conf_set()` performs the matching indexed write sequence, and `pc_conf_lock` is declared as the serialization primitive for shared users.

## Control Flow
Each helper follows the required bus protocol exactly: first output the register index, then read or write the paired data port. Locking is intentionally left to callers via `pc_conf_lock` because different users may need wider critical sections.

## Dependencies
- Includes: `<linux/io.h>`, `<linux/spinlock.h>`, `<linux/types.h>`.
- Externally supplied state or entry points referenced directly: `extern raw_spinlock_t pc_conf_lock`.
- Callable surface visible from this header includes `outb`, `inb`, `outb`, `outb`.

## Integration Points
- Used directly by Cyrix-specific processor helpers and any x86 code that still touches IMCR or similar indexed chipset/CPU registers.
- Depends on generic I/O-port accessors from `<linux/io.h>` and raw spinlocks for serialization.

## Risks
- The ordering requirement is explicit in the hardware protocol; reordering or hiding it behind a different abstraction can touch the wrong indexed register.
- Because the ports are globally shared legacy state, missing caller-side locking can create rare cross-subsystem races.

## Test/Build Signals
- Build coverage is straightforward; runtime relevance is mostly on older hardware or emulation paths that still exercise IMCR/Cyrix-style config registers.
