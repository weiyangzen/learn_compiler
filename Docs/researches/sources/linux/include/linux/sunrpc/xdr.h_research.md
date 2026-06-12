# Research: sources/linux/include/linux/sunrpc/xdr.h

## Purpose
Defines the SUNRPC XDR buffer and stream abstraction plus encode/decode helpers for scalars, opaque data, arrays, pages, and RPC protocol constants.

## Important APIs/data structures
`struct xdr_netobj`, `xdr_buf`, `xdr_stream`, `xdr_array2_desc`, `kxdreproc_t`, and `kxdrdproc_t` are central. APIs initialize buffers/streams, reserve or inline decode space, manage pages/bvecs/scratch buffers, encode/decode words, arrays, opaque auth, strings, booleans, u32/u64, optional item discriminators, and process scattered buffers.

## Control flow
Encoders initialize an `xdr_stream`, reserve aligned space, write big-endian values, add pages when needed, and commit scratch data. Decoders initialize from head/page/tail buffers, inline-decode contiguous spans or copy through scratch buffers, validate lengths, and return `-EMSGSIZE` or `-EBADMSG` on overflow.

## Dependencies
Depends on UIO kvecs, byte order, unaligned access, scatterlists, pages/folios, memory allocation, and RPC message protocol constants.

## Integration points
Used by every SUNRPC client/server program encoder and decoder, auth wrapping, RPC/RDMA chunk processing, NFS/NFSD XDR routines, and generated XDR helpers.

## Risks
XDR requires 4-byte alignment and big-endian encoding. Page/head/tail length accounting, scratch buffer lifetime, maxlen checks, and pointer validity after decode are common bug sources.

## Test/build signals
XDR selftests where available, NFS protocol tests, malformed message rejection, KASAN/KMSAN on scattered buffers, and cross-architecture endian builds are important signals.
