# Research: sources/linux/arch/hexagon/mm/copy_to_user.S

## Purpose
This assembly file instantiates the Hexagon raw copy-to-user helper from the shared user-copy template. It is the low-level primitive for copying kernel data out to user memory with fault recovery.

## Important APIs/Data Structures
The public symbol is `raw_copy_to_user`, selected by defining `FUNCNAME raw_copy_to_user` before including `copy_user_template.S`. Register aliases describe the source, destination, byte count, and saved temporaries expected by the template.

## Control Flow
As with the copy-from-user variant, the real control flow lives in the shared template: alignment handling, bulk transfer, tail copies, and exception-recovery labels. This wrapper supplies the direction-specific symbol and register context for the template expansion.

## Dependencies
It depends on `copy_user_template.S` and on the exception-table/fixup mechanism that makes user faults survivable. The symbol is exported through `kernel/hexagon_ksyms.c` for module consumers.

## Integration Points
Generic `copy_to_user()` paths eventually rely on this raw helper, and `mm/uaccess.c` sits in the same architecture uaccess layer. Page-fault and exception-table logic handle invalid user destinations encountered during the copy.

## Risks
Copy-to-user paths are especially sensitive because they must not overrun user buffers or misreport faulted progress. Any fault-handling bug can produce silent data truncation or kernel faults in a frequently used API.

## Test/Build Signals
Assembly success is the build signal. Runtime validation should exercise full and partial copies, invalid user destinations, and correct byte-residual behavior after faults.
