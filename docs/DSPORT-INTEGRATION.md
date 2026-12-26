# DSport integration notes

This repository is the DSport-owned fork of IPTV Nexus.

## Static endpoints (available after the first successful Pages deployment)

Base URL:

`https://techug256.github.io/iptvds`

| DSport use | Endpoint |
|---|---|
| API manifest | `/api/v1/index.json` |
| Full channel catalogue | `/api/v1/channels.json` |
| Sports channels | `/api/v1/by-category/sports.json` |
| Sports M3U | `/playlists/category/sports.m3u` |
| Merged EPG | `/epg/guide.xml.gz` |
| OpenAPI schema | `/api/v1/openapi.json` |

Do not treat these URLs as live until GitHub Pages has been enabled and the first Sync & Deploy workflow has completed successfully.

## Automation inherited from IPTV Nexus

- Sync & Deploy: scheduled every six hours; generates the catalogue, static API, playlists, guide and site.
- Health Scan: scheduled twice daily.
- EPG Grab: scheduled daily.
- Database Sync and discovery: follow the upstream workflow configuration.

The current fork has its project metadata configured for the DSport Pages URL. The Cloudflare Worker URL is deliberately blank until DSport deploys and configures its own Worker.

## DSport integration rules

1. Treat this repository as a discovery and metadata feed, not as a source of guaranteed playable channels.
2. Import channel metadata into DSport as pending review. Do not automatically publish newly discovered channels.
3. Preserve DSport's manually curated channel records and approval decisions during synchronisation.
4. Use channel IDs and EPG IDs for matching; do not rely on display names alone.
5. EPG coverage depends on the guide sources enabled in `config/epg-grab.yml` and `config/epg-sources.yml`. The current upstream guide configuration does not guarantee coverage for every African, SuperSport, Sky Sports, ESPN or beIN feed.
6. A programme listing is evidence of a scheduled programme, not conclusive proof that it is a specific live fixture. Use event/team/competition matching and allow admin corrections.
7. Use only streams and logos DSport is authorised to index or distribute. A public URL does not itself establish redistribution rights.
8. Never put paid service credentials, private stream URLs, API keys or account tokens in this public repository.

## First-time activation checklist

1. In repository Settings → Pages, select **GitHub Actions** as the build/deployment source.
2. In Actions, enable workflows if GitHub displays an approval banner for the fork.
3. Run **Database Sync** once, then **Sync & Deploy** from the Actions tab.
4. Confirm the Pages deployment succeeded.
5. Open the API manifest above and check its generated counts and timestamps.
6. Only then connect the sports JSON, sports M3U and EPG endpoints to the DSport importer.

## Notes

The fork preserves the upstream Unlicense for the code. That software licence does not grant rights to third-party broadcast streams. Review each source's terms and respect upstream blocklists and takedown requests.
