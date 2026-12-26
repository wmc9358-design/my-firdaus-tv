# FIRDAUS TV

Personal M3U playlist starter for OTT Navigator.

## Files
- `FIRDAUS_TV.m3u`: channel playlist
- `epg.xml`: XMLTV EPG starter structure

## Before using
1. Replace every `STREAM_URL_...` with a direct stream URL you are authorized to access.
2. Replace each `https://example.com/logos/...` with a publicly reachable logo image URL.
3. Add accurate EPG channel IDs and programme schedules to `epg.xml`, or use an authorized XMLTV EPG provider.
4. Keep each M3U `tvg-id` identical to the corresponding XMLTV `<channel id>`.

The sample EPG entry is only a structural example, not a real programme schedule.
Do not put subscription credentials, DRM keys, cookies, or private tokens in a public GitHub repository.
