# Research: sources/linux/include/linux/cpumask_api.h

## Purpose
This compatibility header simply includes `linux/cpumask.h`. It provides a stable include name for code that wants the public cpumask API through `cpumask_api.h`.

## Important APIs/data structures
No new APIs or data structures are declared here. All exposed types, masks, and helpers come from `linux/cpumask.h`.

## Control flow
There is no runtime control flow. Inclusion forwards preprocessing to the full cpumask header.

## Dependencies
Its only dependency is `linux/cpumask.h`.

## Integration points
The integration point is source compatibility for users that include `cpumask_api.h` rather than `cpumask.h`.

## Risks
Because it has no include guard of its own in this snapshot, it relies on `cpumask.h` to prevent repeated declarations. Any semantic change must be made in `cpumask.h`, not here.

## Test/build signals
Build signal is successful compilation of translation units that include this wrapper alone. No runtime tests are applicable beyond cpumask API users.
