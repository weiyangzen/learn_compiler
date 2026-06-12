# Research: sources/linux/drivers/input/mousedev.c

## Purpose

This file implements the legacy `/dev/input/mouse*` and optional `/dev/psaux` compatibility interface. It attaches to input devices with mouse-like events, converts input-core events into PS/2, IntelliMouse, or ExplorerPS/2 byte streams, manages per-client queues, and provides read/write/poll/fasync file operations.

## Important APIs/Data Structures

- `struct mousedev` represents one input device node, including input handle, client list, wait queue, mutex, minor, open count, old ABS state, and liveness.
- `struct mousedev_client` represents an open file with packet queues, PS/2 emulation mode, command sequence tracking, fasync state, and client-specific lock.
- `struct mousedev_hw_data` and `struct mousedev_motion` store accumulated button and motion state before packet generation.
- Event conversion is handled by `mousedev_event()`, `mousedev_touchpad_event()`, `mousedev_abs_event()`, `mousedev_rel_event()`, `mousedev_key_event()`, and `mousedev_notify_readers()`.
- Character-device operations are implemented by `mousedev_open()`, `mousedev_release()`, `mousedev_read()`, `mousedev_write()`, `mousedev_poll()`, and `mousedev_fasync()`.

## Control Flow

- Module init registers the input handler and optionally registers `/dev/psaux` as a misc device.
- When an input device matches `mousedev_ids`, `mousedev_connect()` creates a mousedev node, reserves a minor, registers the device, opens the input handle when clients arrive, and adds it to the mix-device list.
- Input events update accumulated hardware state by type; `SYN_REPORT` causes the accumulated state to be packetized and queued to all readers.
- Reads block or poll until client packets or command responses are available, then emit PS/2-compatible byte packets from the client's circular queue.
- Writes interpret PS/2 command bytes, including sample-rate sequences that switch emulation to IntelliMouse or ExplorerPS/2.
- Disconnect marks the device dead, wakes readers, removes it from mixdev, unregisters the device, and defers final freeing to device lifetime rules.

## Dependencies

- Depends on Linux input handler APIs, device minor allocation, character-device file operations, miscdevice support for psaux, wait queues, spinlocks, mutexes, fasync, and userspace copy helpers.
- Uses module parameters `xres`, `yres`, and `tap_time` to translate absolute touchpad coordinates and tap behavior for legacy clients.
- Input matching is driven by the local `mousedev_ids` table.

## Integration Points

- Bridges modern input devices into legacy mouse character devices under the input class.
- The mix device aggregates events from multiple mousedev instances into a single compatibility stream.
- PS/2 command emulation lets userspace drivers negotiate protocol extensions by writing command sequences to the character node.
- Touchpad absolute events are transformed into relative movement for clients that only understand mouse streams.

## Risks

- Client queues and device lists are shared by interrupt/event paths and file operations; locking errors can lose packets or race disconnect.
- Absolute-to-relative conversion depends on screen resolution and previous samples, so changes can alter legacy pointer acceleration/scale.
- PS/2 command emulation is stateful; incorrect sequence handling can leave clients in the wrong protocol mode.
- The mix device must not hold stale references to disconnected devices.

## Test/Build Signals

- Build signal: input handler, cdev/device, miscdevice, and file-operation symbols compile.
- Runtime signal: `/dev/input/mouseN` appears for matching input devices and emits PS/2-compatible packets on movement/buttons.
- Protocol signal: sample-rate command sequences switch between basic PS/2, IMPS, and IMEX packet formats.
- Disconnect signal: blocked readers wake and receive appropriate EOF/error behavior after the underlying input device is removed.
