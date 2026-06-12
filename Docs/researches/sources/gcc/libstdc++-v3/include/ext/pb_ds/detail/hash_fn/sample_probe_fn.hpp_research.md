# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/hash_fn/sample_probe_fn.hpp

## Purpose
- Documents the expected shape of a custom probe policy by declaring a sample interface.

## Important APIs/Data Structures
- Declares `sample_probe_fn`, its constructors, `swap`, and a protected probing call operator.

## Control Flow
- This is declaration-only documentation; no implementation body is provided in this header.

## Dependencies
- Relies on surrounding PBDS type aliases such as `key_const_reference` being understood by the reader or including context.
- Includes: none directly in this file.

## Integration Points
- Acts as a policy contract example for users supplying custom `Probe_Fn` types to PBDS hash tables.

## Risks
- Because it is only a sample declaration, copying it verbatim without defining the missing types or semantics will not compile.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Macro conditions visible in the file include: PB_DS_SAMPLE_PROBE_FN_HPP.
- Source size is 68 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
