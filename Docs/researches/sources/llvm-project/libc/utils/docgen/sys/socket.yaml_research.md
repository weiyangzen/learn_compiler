# Research: sources/llvm-project/libc/utils/docgen/sys/socket.yaml

## Purpose
- Docgen metadata for the `sys/socket.h` header, listing standardized functions and/or macros and the C/POSIX references used to render libc implementation-status documentation.

## Important APIs/Data Structures
- macros: 50 entries
- functions: 20 entries
- Representative entries: macro `SCM_RIGHTS`, macro `CMSG_DATA`, macro `CMSG_NXTHDR`, macro `CMSG_FIRSTHDR`, macro `CMSG_SPACE`, macro `CMSG_LEN`, macro `SOCK_DGRAM`, macro `SOCK_RAW`, macro `SOCK_SEQPACKET`, macro `SOCK_STREAM`, macro `SOCK_NONBLOCK`, macro `SOCK_CLOEXEC`, function `accept`, function `accept4`, function `bind`, function `connect`, function `getpeername`, function `getsockname`, function `getsockopt`, function `listen`, function `recv`, function `recvfrom`, function `recvmsg`, function `send`.
- Metadata keys used: `c-definition`, `in-latest-posix`.

## Control Flow
- `docgen.py` loads this YAML, validates that each listed item carries at least one recognized standard/reference key, then emits RST tables sorted by item name.

## Dependencies
- Depends on the schema consumed by `sources/llvm-project/libc/utils/docgen/docgen.py`.
- Implementation status is resolved by `Header` helpers against function implementation directories and macro definition files when docgen runs.

## Integration Points
- Integrated as one selectable header input for the docgen command-line choice list; the generated RST contributes to libc header status documentation.

## Risks
- YAML syntax or indentation errors will break `yaml.safe_load` or misclassify entries.
- Missing required reference keys trigger `DocgenAPIFormatError` in `check_api`.
- Duplicate macro/function names can be collapsed by YAML parsing before docgen sees them.

## Test/Build Signals
- Parsed sections: 20 functions, 50 macros; file length: 144 lines.
