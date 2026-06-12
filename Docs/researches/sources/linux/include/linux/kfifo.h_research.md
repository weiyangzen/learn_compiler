# Research: sources/linux/include/linux/kfifo.h

## Purpose
This header provides the generic typed kernel FIFO API, including in-place and dynamically allocated FIFOs, record FIFOs with 1- or 2-byte length prefixes, spinlocked wrappers, user-copy helpers, DMA scatterlist preparation, and low-level implementation hooks.

## Important APIs/Data Structures
`struct __kfifo` stores monotonic `in`/`out` counters, a power-of-two mask, element size, and backing data pointer. Macro-generated FIFO structs use `__STRUCT_KFIFO_COMMON`, `STRUCT_KFIFO`, `STRUCT_KFIFO_PTR`, `STRUCT_KFIFO_REC_1`, and `STRUCT_KFIFO_REC_2` to preserve type checking.
Declaration/initialization APIs include `DECLARE_KFIFO`, `DECLARE_KFIFO_PTR`, `DEFINE_KFIFO`, `INIT_KFIFO`, `kfifo_alloc()`, `kfifo_alloc_node()`, `kfifo_init()`, and `kfifo_free()`. Data APIs include `kfifo_put()`, `kfifo_get()`, `kfifo_peek()`, `kfifo_in()`, `kfifo_out()`, record peek/skip helpers, spinlocked variants, user-copy variants, DMA prepare/finish helpers, and linear-output helpers.
The exported `__kfifo_*` functions implement allocation, initialization, byte/record transfer, user copy, DMA layout, record sizing, and linear reads.

## Control Flow
Callers create an in-place FIFO or allocate backing storage for a pointer FIFO. Producers advance `in` after copying data, while consumers advance `out` after reads or skips. Non-record FIFOs operate in element units; record FIFOs route through `_r` helpers that write/read a length prefix. DMA callers prepare scatterlists, perform transfer externally, then finish by advancing `in` or `out`.

## Dependencies
The header depends on array sizing, spinlocks, type definitions, barriers, errno, scatterlists, DMA address constants, and user pointer annotations. It assumes FIFO sizes are powers of two for in-place buffers.

## Integration Points
Drivers use this API for lock-light single-producer/single-consumer queues, optional spinlocked multi-producer or multi-consumer access, character-device user transfers, and DMA ring staging. The low-level functions are implemented outside the header and hidden behind typed macros.

## Risks
`kfifo_reset()` is unsafe unless all concurrent access is excluded. Single-reader/single-writer lockless use depends on the documented access pattern and memory barriers. Record FIFOs interpret lengths in bytes, while non-record APIs often count elements. DMA finish helpers do no error checking. Macro type tricks can produce confusing compile errors for mismatched buffers.

## Test/Build Signals
Tests should cover in-place and pointer FIFOs, size rounding/allocation errors, full/empty transitions, wraparound, typed put/get, record FIFO length handling, user-copy faults, DMA scatterlist preparation, and spinlocked variants. Sparse/build warnings around user pointers or element types are useful signals.
