# Google Search Console & Analytics Setup Guide for Solaroft

## Step 1: Set Up Google Search Console

### Method 1: DNS Verification (Recommended)
1. Go to: https://search.google.com/search-console
2. Click "Start Now"
3. Select "Domain property" (not URL prefix)
4. Enter your domain: `solaroft.com`
5. Google will show TXT record to add
6. Go to your domain registrar (GoDaddy, Namecheap, etc.)
7. Add the TXT record to DNS settings
8. Wait 24-48 hours for verification
9. Click "Verify" in Search Console

### Method 2: HTML File Verification
1. Download HTML verification file from Search Console
2. Upload to root directory: `https://solaroft.com/verification-file.html`
3. Click "Verify" in Search Console

### Method 3: Google Analytics Verification
1. Link your Google Analytics account
2. Search Console will auto-verify if you have tracking code

## Step 2: Submit Sitemap

1. Go to Search Console > Sitemaps
2. Click "Add/test sitemap"
3. Enter: `sitemap.xml`
4. Click "Submit"
5. Verify status shows "Success"

## Step 3: Configure Google Search Console

### General Settings
1. Go to Settings > Verification
2. Verify your site is verified
3. Set preferred domain (with or without www)

### Coverage
1. Click Coverage menu
2. Fix any "Errors" or "Warnings"
3. Exclude admin/private pages if showing

### Performance
1. Monitor:
   - Average position (where you rank in search)
   - Click-through rate (% clicking your listing)
   - Impressions (times your site showed in search)
   - CTR (clicks / impressions)

### Mobile Usability
1. Check for any mobile issues
2. Fix reported problems

## Step 4: Set Up Google Analytics 4

### Create GA4 Property
1. Go to: https://analytics.google.com
2. Click "Admin" (bottom left)
3. Click "Create Property"
4. Name: "Solaroft Website"
5. Select timezone: Asia/Kolkata
6. Currency: INR

### Get Tracking Code
1. Create a data stream
2. Select "Web"
3. Enter website URL: https://solaroft.com
4. Enter stream name: "Solaroft Website"
5. Copy the Measurement ID: `G-XXXXXXXXXX`

### Add to Website
1. Add this to your `<head>` section:
```html
<!-- Google Analytics 4 -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

## Step 5: Set Up Bing Webmaster Tools

1. Go to: https://www.bing.com/webmasters
2. Click "Add site"
3. Enter domain: `solaroft.com`
4. Choose verification method:
   - XML sitemap
   - robots.txt
   - Meta tag
5. Complete verification
6. Submit sitemap: `/sitemap.xml`

## Step 6: Monitor Performance Metrics

### Key Metrics in Google Search Console
- **Average Position**: Where you rank for keywords
- **CTR**: Percentage of people clicking your result
- **Impressions**: Times your site appears in search
- **Clicks**: Number of clicks to your site

### Target Metrics (First Year)
- Position: < 50 (on first page if possible)
- CTR: > 3% for branded searches
- Impressions: > 100/month
- Clicks: > 10/month

### Key Metrics in Google Analytics
- **Users**: Unique visitors
- **Sessions**: Visit sessions
- **Bounce Rate**: Should be < 50%
- **Session Duration**: Average time on site
- **Conversion Rate**: % achieving goals

## Step 7: Create Search Console Goals

### Goal 1: Contact Form Submission
1. Analytics > Admin > Goals
2. Create new goal: "Contact Form"
3. Type: "Destination"
4. URL: `/thank-you` or confirmation page

### Goal 2: WhatsApp Click
1. Create goal: "WhatsApp Contact"
2. Type: "Event"
3. Event: "external_link"
4. Label contains: "wa.me"

### Goal 3: Service Inquiry
1. Create goal: "Service Inquiry"
2. Track any button clicks to `/contact`

## Step 8: Set Up Local Business Schema

Already done! The website includes:
- LocalBusiness Schema
- Organization Schema
- Contact Information
- Service Schema
- Rating Schema

Validate at: https://schema.org/validate-schema

## Step 9: Monitor Rankings

### Free Tools:
- **Google Search Console**: Built-in ranking data
- **Google Analytics**: Track organic traffic
- **Google Trends**: See search trend data

### Paid Tools (Optional):
- **Semrush**: $119/month
- **Ahrefs**: $99/month
- **Moz Pro**: $99/month

## Step 10: Ongoing Optimization

### Weekly
- [ ] Check Search Console for errors
- [ ] Monitor new queries
- [ ] Check page load times

### Monthly
- [ ] Analyze top performing pages
- [ ] Check CTR and rankings
- [ ] Update meta descriptions for low CTR pages
- [ ] Create content for high-ranking keywords

### Quarterly
- [ ] Review analytics trends
- [ ] Audit internal links
- [ ] Update outdated content
- [ ] Check mobile usability
- [ ] Review conversion goals

## Expected Timeline for Results

**Month 1-2:**
- Site indexed in Google
- Start appearing for branded searches
- 10-100 impressions/month

**Month 3-6:**
- Appear for 10-20 target keywords
- 100-500 impressions/month
- 5-50 clicks/month

**Month 6-12:**
- Rank in top 20 for several keywords
- 500-2000 impressions/month
- 50-500 clicks/month

**Year 2:**
- Rank in top 10 for multiple keywords
- 2000+ impressions/month
- Consistent organic traffic growth

## Contact Information for Solaroft

**Website**: https://solaroft.com
**Phone**: +91-9867799655
**Email**: infosolaroft@gmail.com
**Address**: 414, 4th floor, Daga Plaza, Amravati

## Additional Resources

- **Google Search Central**: https://developers.google.com/search
- **SEO Starter Guide**: https://developers.google.com/search/docs/beginner/seo-starter-guide
- **Mobile-Friendly Test**: https://search.google.com/test/mobile-friendly
- **Page Speed Insights**: https://pagespeed.web.dev
- **Rich Results Test**: https://search.google.com/test/rich-results
- **Google Analytics Help**: https://support.google.com/analytics

---

**Setup Completed**: February 5, 2025
**Next Review Date**: March 5, 2025
