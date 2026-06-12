# Research: sources/linux/drivers/nfc/st95hf/core.c

## Purpose
This file is the main ST95HF NFC transceiver driver. It binds an SPI-attached `st,st95hf` device to the Linux NFC digital stack, performs power-on/reset/protocol setup, implements initiator data exchange for ISO14443A, ISO14443B, and ISO15693, and handles ST95HF-specific response framing and WTX timing.

## Important APIs/Data Structures
The key private state is `struct st95hf_context`, which joins the SPI transport context, `struct nfc_digital_dev`, GPIO/regulator resources, callback state, locks, current RF/protocol state, and ISO14443 frame waiting index. `struct cmd`, `struct param_list`, and `cmd_array[]` define reusable ST95HF command templates for echo, protocol select, register writes, WTX response, and RF field off. `struct st95_digital_cmd_complete_arg` stores the in-flight NFC callback, receive skb, caller argument, and whether the request was RATS.

The exported integration surface is `st95hf_nfc_digital_ops`, especially `in_configure_hw`, `in_send_cmd`, `switch_rf`, and placeholder target-mode hooks. The SPI driver surface is `st95hf_probe()`, `st95hf_remove()`, SPI/OF ID tables, and `module_spi_driver(st95hf_driver)`.

## Control Flow
Probe allocates `st95hf_context`, configures optional `st95hfvin`, initializes SPI completion/lock, obtains the enable GPIO, requests a falling-edge threaded IRQ, sends an SPI reset sequence, runs a POR echo retry loop, allocates and registers the NFC digital device, and initializes the exchange semaphore and remove mutex.

Protocol setup flows through `st95hf_in_configure_hw()` and `st95hf_select_protocol()`. RF tech selection sends ST95HF protocol-select commands and then extra ISO14443A/B demodulation/configuration writes. Framing configuration records the correct ST95HF send/receive transmission flag for ISO14443A.

Command exchange starts in `st95hf_in_send_cmd()`: it allocates a response skb, adjusts the outgoing skb for ST95HF command header and optional ISO14443A transmission flag, records callback state, marks RATS requests, takes `exchange_lock`, and sends the request asynchronously over SPI. The hard IRQ completes synchronous SPI sends, while the threaded IRQ reads the async response, handles WTX frames by reprogramming FDT and sending a WTX response, validates ST95HF/CRC errors, strips ST95HF headers and CRC/status bytes, restores defaults after WTX, and invokes the NFC digital callback.

Removal unregisters/frees the NFC digital device under `rm_lock`, marks `nfcdev_free`, waits for any pending async exchange through `exchange_lock`, resets the controller, and disables the regulator.

## Dependencies
This file depends on Linux GPIO descriptors, regulators, threaded IRQs, semaphores, mutexes, skb helpers, SPI helpers from `spi.h`, and the NFC digital core from `<net/nfc/digital.h>`. It also depends on DT/firmware properties for the compatible string, `enable` GPIO, IRQ, and optional regulator property.

## Integration Points
It integrates downward with `st95hf_spi_send()`, `st95hf_spi_recv_response()`, and `st95hf_spi_recv_echo_res()`. It integrates upward with the NFC digital stack through `nfc_digital_allocate_device()`, `nfc_digital_register_device()`, per-command callbacks, and `nfc_digital_set_drvdata()`. Device binding is through SPI modalias `st95hf` and OF compatible `st,st95hf`.

## Risks
Target-mode operations are placeholders that return success without doing real work. `st95hf_abort_cmd()` is unimplemented. The threaded IRQ uses a static `wtx` flag, which is shared across device instances. Response parsing assumes expected response lengths before indexing CRC/status bytes. The remove path depends on `exchange_lock` and `rm_lock` ordering to avoid callbacks after device free. The ISO14443B select delay comment says 5-6 ms but the code sleeps 50-60 ms.

## Test/Build Signals
Build coverage comes from enabling the ST95HF SPI NFC driver with the NFC digital core and SPI support. Runtime signals include successful probe logs, echo/POR success, NFC digital device registration, IRQ delivery, and successful ISO14443/ISO15693 exchanges. Useful negative tests include missing IRQ/GPIO/regulator, SPI timeout, CRC error responses, WTX handling, remove during an in-flight exchange, and unsupported target-mode calls.
