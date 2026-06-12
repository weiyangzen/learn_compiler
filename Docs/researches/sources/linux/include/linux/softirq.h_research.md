# Research: sources/linux/include/linux/softirq.h

## Purpose
This header is a compatibility include that exposes softirq interfaces by including `linux/interrupt.h`.

## Important APIs/data structures
It declares no local APIs or data structures. Consumers include this file to obtain softirq-related declarations and macros transitively from `linux/interrupt.h`.

## Control flow
There is no local control flow. Compilation control is entirely delegated to the included interrupt header.

## Dependencies
Its only dependency is `linux/interrupt.h`, which supplies the actual softirq and interrupt context interfaces.

## Integration points
Existing code that historically included `linux/softirq.h` continues to build without being rewritten to include `linux/interrupt.h` directly.

## Risks
Because this file is only an include wrapper, any semantic or build change comes from `linux/interrupt.h`. Over-reliance on it can hide the true source of declarations from readers.

## Test/build signals
The relevant signal is compile success for legacy includes. There is no direct runtime behavior to test from this file alone.
