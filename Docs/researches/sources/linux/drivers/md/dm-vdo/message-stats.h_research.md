# Research: sources/linux/drivers/md/dm-vdo/message-stats.h

## Purpose
`message-stats.h` declares the small public interface for formatting VDO configuration and runtime statistics into text buffers.

## Important APIs and Data Structures
- `vdo_write_config(struct vdo *vdo, char **buf, unsigned int *maxlen)` writes config and advances the buffer pointer.
- `vdo_write_stats(struct vdo *vdo, char *buf, unsigned int maxlen)` writes statistics into a fixed buffer.
- The header includes `types.h` for the `struct vdo` declaration and related VDO types.

## Control Flow
- Callers invoke one of the two writers while preparing status/config responses.
- `vdo_write_config()` exposes pointer advancement to support composition with other writers; `vdo_write_stats()` owns its local buffer pointer internally.

## Dependencies
- Depends on VDO core type declarations from `types.h`.
- Implementation depends on broader statistics and VDO state headers.

## Integration Points
- Used by device-mapper message or status paths that need human/machine-readable VDO metrics.
- Bridges core VDO state and external management output.

## Risks
- The asymmetric buffer signatures can be misused if a caller expects both functions to advance external pointers.
- No schema is declared in the header; consumers rely on implementation-defined field names.

## Test/Build Signals
- Compile checks should ensure management/status code sees these declarations with correct `struct vdo` visibility.
- Tests should validate buffer advancement for config and no advancement expectation for stats.
