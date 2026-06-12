# Research: sources/linux/samples/kfifo/record-example.c

## Purpose

kfifo variable-length record sample that validates record FIFO operations and exposes the FIFO through procfs.

## Important APIs and Data Structures

Uses `STRUCT_KFIFO_REC_1` or `kfifo_rec_ptr_1`, `INIT_KFIFO`/`kfifo_alloc`, `kfifo_in`, `kfifo_peek_len`, `kfifo_skip`, `kfifo_out_peek`, `kfifo_out`, `kfifo_is_empty`, user-copy helpers, procfs ops, and mutexes.

## Control Flow

Init initializes the record FIFO, inserts a fixed `hello` record and ten variable-length records, skips the first record, peeks, drains and compares records to expected strings, then creates `/proc/record-fifo`. Procfs reads/writes transfer record FIFO data. Exit removes procfs and frees dynamic storage if used.

## Dependencies

Depends on kfifo record mode, procfs, mutexes, string comparison, and module lifecycle support.

## Integration Points

Built by `CONFIG_SAMPLE_KFIFO`; demonstrates record-length-prefixed FIFO behavior for variable-sized messages.

## Risks

Record size is limited by the one-byte record header form; procfs raw writes must match record FIFO expectations; self-test drains records before exposing procfs.

## Test and Build Signals

Build with kfifo samples. Runtime signal is `record fifo test start` and `test passed`; procfs smoke tests can write/read variable data.
