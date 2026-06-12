# Research: sources/linux/tools/net/sunrpc/extract.sh

## Purpose
`extract.sh` extracts an RPC protocol specification embedded in an RFC-style text document. It is a simple filter that turns lines prefixed with `///` into a standalone `.x` protocol file.

## Important APIs/Data Structures
There are no functions or persistent data structures. The script reads stdin, matches lines beginning with optional spaces plus `///`, and strips the marker with `sed`.

## Control Flow
The pipeline is `grep '^ *///' | sed 's?^ */// ??' | sed 's?^ *///$??'`. Matching lines are retained, a marker followed by a space is removed, and empty marker-only lines become blank lines.

## Dependencies
It depends on POSIX shell, `grep`, and `sed`. Input is expected to be an RFC text document where protocol lines are marked with the convention used by RFC 8166.

## Integration Points
The output can feed the `xdrgen` parser and generator stack as an XDR specification. It is a preprocessing utility for SunRPC protocol documents.

## Risks
Only `///`-marked lines survive, so malformed or inconsistently marked documents produce incomplete specifications. The filter is intentionally textual and does not validate XDR syntax.

## Test/Build Signals
Smoke validation is `./extract.sh < rfcNNNN.txt > protocol.x` followed by `xdrgen lint protocol.x`. A missing or empty output indicates the marker convention did not match.
