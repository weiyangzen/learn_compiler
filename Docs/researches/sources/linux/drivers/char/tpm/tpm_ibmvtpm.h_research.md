# Research: sources/linux/drivers/char/tpm/tpm_ibmvtpm.h

## Purpose
- Defines the CRQ message format, queue state, and per-device bookkeeping for the IBM Power vTPM driver.
- Encodes the transport opcodes shared by probe, interrupt handling, and command submission.

## Important APIs and Data Structures
- `struct ibmvtpm_crq` models one CRQ entry exactly as the hypervisor transport expects it.
- `struct ibmvtpm_crq_queue` stores the CRQ ring base, current index, entry count, and waitqueue.
- `struct ibmvtpm_dev` bundles VIO device state, CRQ DMA mapping, RTCE buffer metadata, locks, waitqueues, result length, version, and in-flight command state.
- Macros such as `INIT_CRQ_CMD`, `VTPM_TPM_COMMAND`, and `VTPM_GET_RTCE_BUFFER_SIZE_RES` define the transport protocol values.

## Control Flow
- The driver allocates one `ibmvtpm_dev` per bound VIO device and uses the CRQ ring plus RTCE buffer for all subsequent transport.
- Response message bits are identified by `VTPM_MSG_RES`, allowing the interrupt handler to distinguish incoming replies from empty entries.

## Dependencies
- Depends on kernel device, VIO, DMA, waitqueue, and endian types brought in by the implementation file.

## Integration Points
- Shared exclusively with `tpm_ibmvtpm.c`, but it codifies the host/guest CRQ protocol boundary.
- The CRQ constants directly inform probe-time handshakes, runtime command posting, and suspend/resume messaging.

## Risks
- The structure layout is protocol-sensitive; any packing or alignment drift would break CRQ interpretation.
- `struct ibmvtpm_dev` mixes control-plane and data-plane state, so misuse of fields like `tpm_processing_cmd` or `res_len` can affect both IRQ and command paths.

## Test/Build Signals
- Build signal: this header is the authoritative compile-time contract for `tpm_ibmvtpm.c`; protocol or type mistakes should fail obviously at compile or runtime.
- Review signal: the opcode set exposes the full expected lifecycle of the virtual TPM transport.
