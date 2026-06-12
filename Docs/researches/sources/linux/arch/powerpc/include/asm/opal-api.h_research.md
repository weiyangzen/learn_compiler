# Research: sources/linux/arch/powerpc/include/asm/opal-api.h

## Purpose
Provides the low-level OPAL firmware ABI: status codes, tokens, enumerations, message formats, and error/event structures shared between the kernel and OpenPOWER firmware.

## Important APIs/data structures
- Return/status macros such as `OPAL_SUCCESS`, `OPAL_BUSY`, `OPAL_UNSUPPORTED`, and `OPAL_ASYNC_COMPLETION` define the base result contract.
- Large enum sets describe freeze states, PCI error severity, MMIO window types, exception handlers, pending state, thread status, and more.
- ABI structs such as `opal_msg`, `opal_ipmi_msg`, `OpalMemoryErrorData`, `OpalHMIEvent`, and multiple PCI/PHB diagnostic structures define firmware-owned payload formats.

## Control flow
This header is declarative ABI surface. Higher-level wrappers pass tokenized arguments to firmware and interpret asynchronous messages, diagnostic records, and status codes according to these enum and struct definitions.

## Dependencies
Self-contained from the architecture side; the main dependency is that kernel and firmware agree on exact numeric values and packed struct layouts.

## Integration points
Included by `asm/opal.h` and any PowerNV or OPAL-aware subsystem that marshals calls, events, logs, or platform diagnostics.

## Risks
This is firmware ABI, so layout or constant drift is high risk. Many structures are consumed cross-boundary and must remain byte-accurate.

## Test/build signals
Signals include successful PowerNV builds, OPAL call-site compilation against the declared enums/structs, and runtime event/log decoding.
