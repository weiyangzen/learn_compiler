# Research: sources/linux/arch/mips/include/asm/sn/sn0/hub.h

## Purpose
This header is the top-level IP27 hub include that aggregates the PI, MD, IO, and NI register definitions and exposes a small common helper for retrieving the local NASID.

## Important APIs/Data Structures
It defines hub-wide constants such as `HUB_PASSWORD`, chip IDs, hub revision codes, and uncached attribute selectors (`UATTR_*`). Its most substantive API is `get_nasid()` for C and `GET_NASID_ASM` for assembly, both of which read `NI_STATUS_REV_ID` and extract `NSRI_NODEID_MASK >> NSRI_NODEID_SHFT`. The header also includes the four major sub-block register headers: `hubpi.h`, `hubmd.h`, `hubio.h`, and `hubni.h`.

## Control Flow
The only executable logic is the local NASID read helper, implemented once in assembly macro form and once as a static inline C function. Everything else is compositional: this header acts as the entry point that collects the other hub block definitions into one namespace.

## Dependencies
It depends directly on `asm/sn/sn0/addrs.h` and on the included subheaders for PI, MD, IO, and NI register definitions. The NASID helper depends on `LOCAL_HUB_L`, `NI_STATUS_REV_ID`, and the NI status-field masks.

## Integration Points
Any SN0 code that needs a single include for hub register access can use this header. `asm/sn/agent.h`, `asm/sn/gda.h`, and broader SGI platform code all depend on the subheaders and `get_nasid()` helper exposed here.

## Risks
Although this header is mostly aggregative, `get_nasid()` is a foundational primitive. If its mask or shift is wrong, every local-node decision built on NASID becomes wrong. The included register namespaces are also broad, so consumers can easily couple themselves tightly to raw hub hardware.

## Test/Build Signals
Build signal: successful inclusion by SN0 low-level code in both C and assembly contexts. Runtime signals are correct local NASID detection and coherent access to the PI/MD/IO/NI register definitions through one umbrella include.
