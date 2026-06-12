# Research: sources/linux/drivers/media/pci/ivtv/ivtv-routing.c

## Purpose
Programs audio and video routing for the currently selected ivtv input/output path across card-specific muxers, GPIO routing, audio chips, and video filter chips.

## Important APIs/Data Structures
Exports `ivtv_audio_set_io` and `ivtv_video_set_io`. It uses `struct ivtv`, `struct ivtv_card_audio_input`, card input descriptors, active input indices, hardware capability masks, and constants from msp3400, m52790, upd64031a, and upd64083 interfaces.

## Control Flow
Audio routing chooses the radio or selected TV audio input, programs the optional muxer output, then routes the audio subdevice. Video routing sends the active video input to the main digitizer, classifies tuner/S-Video/composite input type, and programs GPIO, upd64031a, and upd6408x routing according to card flags and input type.

## Dependencies
Depends on ivtv driver/card/GPIO/I2C helpers and media subdevice routing calls. Hardware-specific constants come from included media chip headers.

## Integration Points
Called after input/radio changes from ioctl and control paths. It bridges logical V4L2 input selection to physical board routing.

## Risks
Routing is board-specific. Wrong input classification or hardware flag checks can mute audio, select the wrong connector, or bypass required comb/filter chips. Radio mode changes use different input structures.

## Test/Build Signals
Runtime checks include switching all enumerated inputs, radio/TV transitions, tuner/composite/S-Video capture, and confirming expected subdevice routing calls in debug logs.
