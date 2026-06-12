# Research: sources/linux/arch/um/drivers/vector_user.h

## Purpose
- Declares the transport tokens, parsed-argument structures, FD bundle layout, and helper entry points used by UML's vector networking backend.

## Important APIs/Data Structures
- Key types include declared structs `arglist`, `vector_fds`.
- Primary callable surface includes `uml_vector_recvmsg`, `uml_vector_sendmsg`, `uml_vector_writev`, `uml_vector_sendmmsg`.
- Important constants/macros include `MAXVARGS`, `TOKEN_IFNAME`, `TRANS_RAW`, `TRANS_RAW_LEN`, `TRANS_TAP`, `TRANS_TAP_LEN`, `TRANS_GRE`, `TRANS_GRE_LEN`, `TRANS_L2TPV3`, `TRANS_L2TPV3_LEN`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.

## Dependencies
- Driver dependencies lean on the UML host abstraction layer (`os.h`, `um_malloc.h`, IRQ helpers, or logic-I/O helpers) rather than direct host syscalls alone.

## Integration Points
- Its closest integration surface is `sources/linux/arch/um/drivers/vector_user.c`, which provides the corresponding declarations or implementation half for this file.

## Risks
- Host resource management is a primary risk area here: short I/O, failed ioctls, or incomplete cleanup can leak descriptors or leave guest-visible state inconsistent.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
