# Research: sources/linux/include/uapi/linux/kfd_sysfs.h

## Purpose
`kfd_sysfs.h` defines constants exported through AMD KFD sysfs topology nodes. It names HSA capability bits, debug properties, memory heap types and flags, cache types, I/O link types, and I/O link flags.

## Important APIs/Data Structures
The header is macro-only. Capability bits include hot-pluggable, ATS, shared graphics, queue-size properties, watch points, doorbell type, debug support, memory EDC/RAS, SVM support, coherent host access, firmware debug support, precise ALU support, and reset capabilities. It also defines second capability-word bits, debug watch/dispatch flags, memory heap type IDs, memory flags, cache type bits, I/O link type IDs, and I/O link flags.

## Control Flow
User-space topology discovery reads numeric values from KFD sysfs files and decodes bitfields with these constants. Runtimes use the decoded capabilities to decide queue setup, memory allocation strategy, SVM support, debug feature availability, cache interpretation, and peer-link behavior.

## Dependencies
The header has no include dependencies and declares no structures.

## Integration Points
It integrates with `/sys/class/kfd/kfd/topology`, HSA runtimes, GPU topology discovery, memory and cache enumeration, peer-to-peer link setup, and debugger capability checks.

## Risks
Reserved masks must be ignored by consumers. Capability bits describe hardware/driver availability but do not by themselves grant permission to use a feature. Doorbell/watchpoint fields require mask/shift decoding rather than direct boolean testing.

## Test/Build Signals
Build checks should compile topology parsers. Runtime tests should read sysfs topology on AMD KFD systems, decode capability fields, ignore reserved bits, and compare KFD sysfs capabilities with ioctl-reported debug or SVM behavior.
