# Research: sources/linux/sound/drivers/opl4/opl4_proc.c

## Purpose
`opl4_proc.c` exposes OPL4 memory through an ALSA proc data entry named `opl4-mem`. It allows reading ROM/RAM content and, for non-ML OPL4 hardware, writing external memory.

## Important APIs/data structures
- `snd_opl4_mem_proc_open()` and release enforce exclusive proc memory access with `memory_access`.
- `snd_opl4_mem_proc_read()` and write copy data through temporary vmalloc buffers and call OPL4 memory access helpers.
- `snd_opl4_create_proc()` creates and configures the info entry.
- `snd_opl4_free_proc()` frees the proc entry.

## Control flow
OPL4 creation calls `snd_opl4_create_proc()` when proc support is compiled. The entry size is set to 4 MiB for writable external-memory OPL4 hardware or 1 MiB for OPL4-ML internal ROM. Open checks and increments an access counter under `access_mutex`; read/write allocate a kernel buffer, transfer to/from user space, and perform serialized memory access through `snd_opl4_read_memory()` or `snd_opl4_write_memory()`.

## Dependencies
The file depends on `CONFIG_SND_PROC_FS`, ALSA info/proc APIs, vmalloc, user-copy helpers, and OPL4 memory accessors from `opl4_lib.c`.

## Integration points
`opl4_lib.c` creates and frees the proc entry. The proc interface shares `access_mutex` with sequencer use constraints, preventing simultaneous memory access where the driver tracks it.

## Risks
Read/write allocate `count` bytes directly, so large reads can fail or pressure vmalloc. There is no explicit bounds check against entry size in the read/write helpers themselves; correctness depends on proc core behavior and user offsets. Memory writes can affect external SRAM contents and are disabled only through entry mode for OPL4-ML.

## Test/build signals
Build only when `CONFIG_SND_PROC_FS` is enabled. Runtime signals include the `opl4-mem` proc entry with expected size/mode, successful bounded reads, writable behavior on non-ML hardware, and `-EBUSY` on concurrent opens.
