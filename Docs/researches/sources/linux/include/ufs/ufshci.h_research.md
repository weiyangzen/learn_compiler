# Research: sources/linux/include/ufs/ufshci.h

## Purpose
This header defines UFS Host Controller Interface register offsets, bit masks, descriptor layouts, command/status fields, PRDT formats, crypto registers, and MCQ register geometry.

## Important APIs/Data Structures
It defines register enums for core UFSHCI, MCQ config/runtime/interrupt registers, capability masks, interrupt/status bits, UIC command opcodes, transfer/task request descriptor fields, UTRD/UTMRD structures, command descriptor layouts, PRD entries, crypto capability/config registers, and helper `ufshci_version()`.

## Control Flow
The host driver programs registers from this header to enable the controller, submit transfer/task requests, process completions/errors, issue UIC commands, configure interrupt aggregation, and handle MCQ queues.

## Dependencies
It includes `<linux/types.h>` and `<ufs/ufs.h>` for protocol structures embedded in command descriptors.

## Integration Points
It integrates directly with `ufshcd.h` register accessors and every UFS host implementation that talks to UFSHCI-compliant hardware.

## Risks
Register offsets and bit masks are hardware ABI. Misinterpreting version-dependent capability bits can enable unsupported features. Descriptor layout changes can corrupt DMA-visible command memory.

## Test/Build Signals
Signals include controller version/capability detection, request list readiness, interrupt delivery, UIC command completion, successful DMA I/O, and MCQ operation on UFSHCI 4.x-capable hosts.
