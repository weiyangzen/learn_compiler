# Research: sources/libunwind/src/ia64/Gcreate_addr_space.c

## Purpose
- This file implements IA-64 `unw_create_addr_space()`, the constructor for a non-local libunwind address space populated by caller-provided accessors.
- It turns a table of memory and register callbacks into a concrete `unw_addr_space_t` object with endianness metadata.

## Important APIs/Data Structures
- The single exported API is `unw_create_addr_space(unw_accessors_t *a, int byte_order)`.
- The important data structure is `unw_addr_space_t`, whose accessor table and `big_endian` flag are initialized here.

## Control Flow
- In `UNW_LOCAL_ONLY` builds the function immediately returns `NULL`, because a synthetic remote address space is meaningless in that configuration.
- Otherwise the function validates `byte_order`, allocates and zeroes the address-space object, copies the accessor table, then derives the effective endianness from the argument or host default.

## Dependencies
- The file depends on `unwind_i.h` for address-space types and on generic byte-order helpers such as `byte_order_is_valid()`, `byte_order_is_big_endian()`, and `target_is_big_endian()`.
- It also depends on `malloc()` and `memset()` because the object is heap-backed and lifetime-managed outside this file.

## Integration Points
- Remote unwinding front ends call this constructor before initializing cursors against another process, core image, or synthetic target.
- The resulting object is consumed by IA-64 cursor initialization, unwind-table search, and remote register access paths that call through `as->acc`.

## Risks
- A bad accessor table or wrong endianness choice will not fail here beyond basic validation; the object can be constructed successfully and only fail later during unwinding.
- Returning `NULL` for both allocation failure and invalid byte-order input makes error diagnosis dependent on the caller's context.

## Test/Build Signals
- The build signal is that the constructor compiles in both local-only and remote-capable configurations.
- A practical runtime signal is successful remote cursor use with correctly configured accessors, because this file performs only shallow setup and no self-test.
